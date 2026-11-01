# Legal matter email delivery in Go

Infrai exposes one api for legal matter email. The CLI flow sends a signed-document notice and a deadline follow-up. It uses one `INFRAI_API_KEY` in env and plain HTTP from Go. Request boundary stays visible.

## The request a maintainer runs

```bash
export INFRAI_API_KEY=your-key
export MATTER_CLIENT_EMAIL=client@example.com
export SIGNED_DOCUMENT_URL=https://files.example.com/M-1042/signed.pdf
go run .
```

The command creates a domain-shaped `Matter`. It sends two messages and prints both `message_id` values. Payload fields are `to`, `subject`, `html`. Service picks default sender.

## Domain onboarding

Call `VerifyDomain` with your controlled domain. The returned `verification.status` is the state to store in an onboarding check before routing client mail.

```go
status, err := client.VerifyDomain("mail.example.com", "onboarding-mail-example")
if err != nil { return err }
fmt.Println(status)
```

Provider returns SPF, DKIM, DMARC records for that step. Keep them in the domain change process. Persist observed status with matter-mail config.

## Why the client is shaped this way

Every write carries a caller-owned request id. Repeat runs use stable ids from the matter. Client retries HTTP 429 with exponential delay, honoring `Retry-After`. Decode responses as `{ok, data, error, metadata}`. Non-OK envelope returns a Go error.

No generic mail abstraction. `Matter` sets client address, signed-document link, due window. `FollowUpSubject` makes deadline decision explicit. `go test ./...` checks due-matter branch offline.

## Verify locally

Input: `Matter{ID: "M-1042", DueDays: 0}`. Expected: `Action required: signed document`.

```bash
go test ./...
```

## License

MIT

## Before this ships: Go Legal Matter Email

The code is intentionally minimal. Setup required before production:

**Account & key**

**Go Legal Matter Email:** Get one key from the [Infrai console](https://infrai.cc). That one key and one bill cover every capability; call from any language over plain REST, no SDK. Billing docs: https://docs.infrai.cc.

**Go Legal Matter Email: Email deliverability (required for real sending)**
- **Go Legal Matter Email:** Default mail uses a **shared** verified sender. OK for tests. Generic From, limited volume, shared reputation.
- **Go Legal Matter Email:** Production: verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`. Add returned **SPF / DKIM / DMARC** DNS records. Send with `from: "you@mail.yourco.com"`.
- **Go Legal Matter Email:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.