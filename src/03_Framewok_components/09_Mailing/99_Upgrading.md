# Upgrading

This page lists what changed in the PHP 8.3 version of `wonderwp/mailing`, and how to adapt a plugin that sends email or overrides the mailer.

## Old → New

| Old | New |
|---|---|
| `WonderWp\Component\Mailing\Gateways\SwiftMailerMailer` and the `wwp.mailing.mailer.swift_transport` container key | removed |
| `EmailResult::jsonSerialize()` returns every public property (`to`, `subject`, `body`, `headers`, the mailer instance, …) | returns only `code`, `data` and `msgKey` |
| `AbstractEmailException::jsonSerialize()` returns every property of the exception, `WP_Error` objects included | returns `message`, `code`, `details` (scalars only) and `type` |
| A body is sent as HTML whenever it contains `<body` anywhere | a body is sent as HTML only when it **starts** with an HTML tag (`<html`, `<!doctype html`, `<body`, ignoring leading whitespace), unless you call `setIsHtml()` |
| `WpMailer::setReplyTo()` returns nothing | returns `$this`, like the other setters |
| Mandrill: a plain-text body with no template is sent in `message.html` | sent in `message.text`; `message.html` is only filled for an HTML body |
| Mandrill: `track_opens` and `track_clicks` default to `true`, `url_strip_qs` defaults to `false` | `track_opens` and `track_clicks` default to `false`, `url_strip_qs` defaults to `true`; pass them in `send(['message' => [...]])` to override |

## Breaking changes

**`SwiftMailerMailer` is removed.** It never sent an email on this branch (its setters wrote to a SwiftMailer message that `send()` never read), and SwiftMailer itself is no longer maintained. If you built it directly or redefined `wwp.mailing.mailer.swift_transport`, switch to `WpMailer` (the default) or [`MandrillMailer`](03_Overriding_the_mailer.md#mandrill) instead.

**`EmailResult` and mailing exceptions no longer serialize every property to JSON.** If you returned an `EmailResult` or a caught exception straight from an Ajax/REST endpoint and read fields other than `code`/`data`/`msgKey` (for the result) or `message`/`code`/`details`/`type` (for the exception) on the client, add what you need yourself — see [Reading the send result](02_Reading_the_send_result.md). This was done to stop recipient addresses and raw error objects from leaking into client-visible JSON.

**HTML detection is narrower.** A body like `Please see the <body of evidence> below` used to be sent as HTML because it contains `<body`; it is now sent as plain text, since it doesn't start with a tag. If you rely on this package's own detection, make sure your HTML body actually starts with an HTML tag, or call `setIsHtml(true)` explicitly to be certain.

**Mandrill sends a plain-text body as `text`, not `html`.** If you read the Mandrill payload (`computeJsonPayload()`) or a webhook from Mandrill and expected a non-template body in `message.html`, look at `message.text` instead when the body isn't HTML.

**Mandrill tracking is off by default.** If you relied on open/click tracking or query-string stripping being on without asking for it, pass `send(['message' => ['track_opens' => true, 'track_clicks' => true, 'url_strip_qs' => false]])`.

## Methods that now work

- `WpMailer::setReplyTo()` chains like the other setters, and the reply-to address and name are actually used.
- `AbstractMailer::addAttachment()` and `addBccs()` were no-ops or buggy before (the attachment was never queued, and `addBccs()` added its addresses as Cc instead of Bcc); both now work as documented in [Sending an email](01_Sending_an_email.md).
- The `altBody` set with `setAltBody()` is now actually sent to PHPMailer.
- Calling a mailer's setters again for a second email no longer duplicates headers from the first one.
- Mandrill now sends `addCc()`/`addBcc()` recipients, and keeps the name set on `setReplyTo()`.

## See also

- [Sending an email](01_Sending_an_email.md) — the default mailer
- [Overriding the mailer](03_Overriding_the_mailer.md) — Mandrill and your own gateways
- [Reading the send result](02_Reading_the_send_result.md) — the new, minimal JSON shape
