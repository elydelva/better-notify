# better-notify — Plan d'implémentation

> Notifications multi-canal. Email, SMS, push, in-app. Template engine, préférences, digest, dedup.

**Conventions** : [ECOSYSTEM.md](../better-agnostic/ECOSYSTEM.md) dans better-agnostic.

---

## Problème résolu

Les notifications partent dans tous les sens : Resend pour les emails, Twilio pour les SMS, FCM pour le push, une table custom pour l'in-app. Chaque canal a son API, son format, sa logique de retry.

- **Duplication** : Le même event (ex: facture payée) doit être envoyé par email ET push. Code dupliqué.
- **Préférences** : L'user a désactivé les emails marketing. Il faut vérifier partout.
- **Templates** : Un template par canal, par event. Gestion chaotique.
- **Spam** : 50 commentaires = 50 emails. Il faut des digests.
- **Dedup** : La même notif envoyée deux fois par erreur.

better-notify unifie : un seul `notify.send(event, recipient, data)`. Le système route selon les règles, respecte les préférences, applique les templates, et gère retry/dedup/digest.

---

## Concepts clés

| Concept | Description |
|---------|-------------|
| **Event** | Identifiant de type de notification : `invoice.paid`, `user.welcome`, `auth.otp`. |
| **Recipient** | `{ id, channels: { email, phone, pushToken } }`. Les canaux disponibles pour cet user. |
| **Channel** | `email`, `sms`, `push`, `inapp`. Un adapter par canal. |
| **Routing** | Règles déclaratives : quel(s) canal(aux) pour quel event. |
| **Pipeline** | routing → preferences → dedup → [digest buffer \| send] → template → adapter → retry → log. |

---

## Exemple d'usage

```ts
import { createNotify } from "@better-notify/core";
import { createResendAdapter } from "@better-notify/adapter-resend";
import { createTwilioAdapter } from "@better-notify/adapter-twilio";
import { createInappAdapter } from "@better-notify/adapter-inapp";
import { createTemplatePlugin } from "@better-notify/plugin-template";
import { createRoutingPlugin } from "@better-notify/plugin-routing";
import { createPreferencesPlugin } from "@better-notify/plugin-preferences";
import { createRetryPlugin } from "@better-notify/plugin-retry";

const notify = createNotify({
  adapters: [
    createResendAdapter({ apiKey: process.env.RESEND_API_KEY }),
    createTwilioAdapter({ accountSid: "...", authToken: "..." }),
    createInappAdapter({ db }),
  ],
  plugins: [
    createTemplatePlugin({
      engine: "react-email",
      directory: "./templates",
    }),
    createRoutingPlugin({
      rules: [
        { match: { event: "auth.otp" }, channels: ["sms"] },
        { match: { event: "invoice.*" }, channels: ["email", "push"] },
        { match: { event: "*" }, channels: ["email"] },
      ],
    }),
    createPreferencesPlugin({ adapter: dbAdapter, defaults: { ... } }),
    createRetryPlugin({ adapter: redisAdapter(), strategies: { ... } }),
  ],
});

// Un seul appel — le système route
await notify.send("invoice.paid", {
  id: userId,
  channels: {
    email: "user@example.com",
    pushToken: "fcm-token-xxx",
  },
}, {
  invoice: { number: "2024-001", amount: 150 },
  user: { firstName: "Alice" },
});

// Forcer un canal
await notify.sendTo("sms", recipient, { otp: "123456" });
```

---

## Fonctionnement détaillé des plugins

### plugin-template (P0)

**Problème** : Les données brutes ne sont pas un email. Il faut un sujet, un corps, un format par canal.

**Fonctionnement** :
- Définition par event + canal : `notify.template.define('invoice.paid', 'email', { subject: (data) => ..., render: (data) => <InvoicePaidEmail /> })`.
- Engines : React Email, Handlebars, MJML.
- À l'envoi, le plugin résout le template, hydrate avec les données, et passe le résultat à l'adapter.
- Fallback : si pas de template SMS, on envoie uniquement email (configurable).

### plugin-routing (P0)

**Problème** : Quel canal pour quel event ? La logique est souvent éparpillée.

**Fonctionnement** :
- Règles : `{ match: { event: 'auth.otp' }, channels: ['sms'] }` — OTP toujours par SMS.
- `{ match: { event: 'invoice.*' }, channels: ['email', 'push'], fallback: 'email' }` — si push échoue, email suffit.
- `{ match: { event: '*' }, condition: (recipient) => !recipient.channels.email, channels: ['sms'] }` — pas d'email → SMS.
- Le routing s'applique **avant** les préférences. Les préférences peuvent réduire les canaux, jamais en ajouter.

### plugin-preferences (P0)

**Problème** : L'user a opt-out pour les emails marketing. Il faut vérifier avant chaque envoi.

**Fonctionnement** :
- Adapter (DB) pour stocker les préférences par user.
- Defaults : `{ 'invoice.*': { email: true, sms: false }, 'marketing.*': { email: false }, '*': { email: true } }`.
- Avant envoi : pour chaque canal résolu par le routing, on vérifie si l'user a opt-out. Si oui, on skip silencieusement.
- `notify.preferences.get(userId)`, `notify.preferences.set(userId, 'marketing.*', { email: false })`.
- `notify.preferences.getUnsubscribeUrl(userId, event, channel)` : lien signé pour la page unsubscribe.
- `notify.preferences.handleUnsubscribe(token)` : vérifie le token et applique l'opt-out.

### plugin-retry (P1)

**Problème** : Les providers (Resend, Twilio) peuvent échouer temporairement.

**Fonctionnement** :
- Stratégies par canal : `{ email: { attempts: 3, backoff: 'exponential', initialDelay: '30s' } }`.
- Adapter (Redis) pour la queue de retry.
- En cas d'échec : réessai selon le backoff. Après épuisement : `onExhausted` (dead-letter) — log, alerte, ou fallback canal.
- `notify.retry.getQueue()`, `notify.retry.getDeadLetters()`, `notify.retry.replay(id)`.

### plugin-dedup (P1)

**Problème** : Le même event pour le même user envoyé deux fois (bug, double clic) = spam.

**Fonctionnement** :
- Règles : `{ match: { event: 'invoice.paid' }, window: '24h', key: (payload) => \`${recipient.id}:${payload.data.invoice.id}\` }`.
- Clé de déduplication stockée en cache (Redis). Si la clé existe dans la fenêtre, on skip.
- Règle globale : `{ match: '*', window: '5m' }` — même event, même user, même canal → skip sous 5 min.

### plugin-digest (P2)

**Problème** : 10 commentaires = 10 emails. Il faut un seul email avec la liste.

**Fonctionnement** :
- Règles : `{ match: { event: 'comment.created' }, window: '1h', channel: 'email', render: (notifications) => <CommentsDigestEmail /> }`.
- Les notifications sont bufferisées. À la fin de la fenêtre (ou au flush manuel), un seul envoi avec le batch.
- `notify.digest.flush(userId, event?)` : forcer l'envoi immédiat.

### plugin-inapp (P1)

**Problème** : L'in-app est un canal spécial : il faut stocker ET exposer une API de lecture + temps réel.

**Fonctionnement** :
- Adapter DB pour stocker. Realtime (SSE, WebSocket, Pusher) pour notifier le client.
- `notify.inapp.getAll(userId, { unreadOnly, limit })`, `notify.inapp.getUnreadCount(userId)`.
- `notify.inapp.markAsRead(userId, id | 'all')`, `notify.inapp.delete(userId, id)`.
- `notify.inapp.sseHandler()` : handler à monter sur le serveur pour le stream temps réel.

### plugin-log (P1)

**Problème** : Tracer les envois pour le support, la compliance, le debug.

**Fonctionnement** :
- Chaque envoi (sent, failed, skipped) → `audit.log('notify.sent', ...)` si better-audit fourni.
- Ou adapter DB standalone.
- Redaction : `data.otp`, `data.password` ne sont jamais logués.
- `notify.log.getHistory(userId)`, `notify.log.getDeliveryRate(event, channel)`.

### plugin-schedule (P2)

**Problème** : Envoyer une notif à une date future (rappel) ou récurrente (digest hebdo).

**Fonctionnement** :
- `notify.schedule('invoice.reminder', recipient, data, { sendAt: new Date('...') })`.
- `notify.schedule('weekly.digest', recipient, data, { cron: '0 9 * * MON', timezone: 'Europe/Paris' })`.
- Adapter (Redis, pg) pour stocker les jobs planifiés.
- `notify.schedule.cancel(jobId)`, `notify.schedule.list(userId)`.

---

## Adapters (providers) par canal

| Adapter | Canal | Provider | Usage |
|---------|-------|----------|-------|
| `adapter-resend` | email | Resend | Email moderne, DX excellent |
| `adapter-nodemailer` | email | SMTP | Generic, tout provider SMTP |
| `adapter-sendgrid` | email | SendGrid | Alternative cloud |
| `adapter-ses` | email | AWS SES | AWS stack |
| `adapter-twilio` | sms | Twilio | SMS |
| `adapter-vonage` | sms | Vonage | Alternative SMS |
| `adapter-fcm` | push | Firebase FCM | Push mobile/web |
| `adapter-web-push` | push | Web Push API | Push web |
| `adapter-inapp` | inapp | DB (Drizzle) | Stockage + lecture |

---

## Ordre de résolution à l'envoi

```
1. routing     → résout les canaux (ex: email + push)
2. preferences → filtre (user a opt-out push → reste email)
3. dedup       → skip si déjà envoyé dans la fenêtre
4. digest?     → buffer ou send immédiat
5. template    → rendu du contenu
6. adapter     → envoi
7. retry       → si échec, réessai
8. log         → trace
```

---

## Structure des packages (kebab-case)

```
packages/
  core/
  types/
  errors/
  adapter-resend/
  adapter-nodemailer/
  adapter-twilio/
  adapter-fcm/
  adapter-inapp/
  plugin-template/
  plugin-routing/
  plugin-preferences/
  plugin-retry/
  plugin-dedup/
  plugin-digest/
  plugin-inapp/
  plugin-log/
  plugin-schedule/
  client/
  cli/
```

---

## TODO

- [ ] Scaffold monorepo
- [ ] Core : types, adapter interface, send/sendTo
- [ ] adapter-resend, adapter-nodemailer
- [ ] plugin-template
- [ ] plugin-routing, plugin-preferences
- [ ] plugin-log, plugin-retry, plugin-dedup
- [ ] adapter-twilio, adapter-fcm, adapter-inapp
- [ ] plugin-inapp, plugin-digest, plugin-schedule
- [ ] client, cli
- [ ] Conformance, E2E, docs
