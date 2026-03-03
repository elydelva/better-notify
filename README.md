# better-notify

A headless, **pure TypeScript** notify engine. Multi-channel notifications (email, SMS, push, in-app) with templates, preferences, and adapters — without coupling to a specific framework or database. Same philosophy as better-auth — but for notify.

## Install

```bash
bun add @better-notify/core @better-notify/adapter-resend
```

## Usage

```ts
import { createNotify } from "@better-notify/core";
import { createResendAdapter } from "@better-notify/adapter-resend";

const notify = createNotify({
  adapters: [createResendAdapter({ apiKey: process.env.RESEND_API_KEY })],
});

await notify.send("invoice.paid", recipient, {
  invoice: { number: "2024-001", amount: 150 },
  user: { firstName: "Alice" },
});
```

## Packages

| Package | Description |
|---------|-------------|
| `@better-notify/core` | Engine, send, sendTo, adapter interface |
| `@better-notify/types` | NotificationPayload, NotificationResult |
| `@better-notify/errors` | NotifyError, DeliveryError |
| `@better-notify/adapter-resend` | Resend email |
| `@better-notify/adapter-nodemailer` | SMTP email |
| `@better-notify/adapter-twilio` | SMS |
| `@better-notify/adapter-fcm` | Firebase push |
| `@better-notify/adapter-inapp` | In-app storage |
| `@better-notify/plugin-template` | React Email, Handlebars |
| `@better-notify/plugin-routing` | Channel routing rules |
| `@better-notify/plugin-preferences` | User opt-out |
| `@better-notify/plugin-retry` | Retry with backoff |
| `@better-notify/client` | HTTP client |
| `@better-notify/cli` | CLI |

## Development

```bash
bun install
bun run build
bun run test
bun run lint
bun run typecheck
```

## License

MIT — see [LICENSE](LICENSE)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

## Code of Conduct

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
