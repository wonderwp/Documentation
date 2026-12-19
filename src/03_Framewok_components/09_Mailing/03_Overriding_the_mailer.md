# Overriding the mailer

This page shows how to replace the default mailer of the whole site, or give a service another mailer. Most sites never need it: the default mailer goes through `wp_mail()`, and SMTP is set up in WordPress (see [Sending an email](01_Sending_an_email.md)).

## When to override

- The emails must go through the HTTP API of a sending service, Mandrill for example, instead of `wp_mail()`.
- A test must run your service without sending anything.
- You write a gateway for another service.

## Replacing the mailer of the whole site

Redefine the container key `wwp.mailing.mailer` in **one** plugin manager's `register(Container $container)` method. Keep it a factory, so that each read still returns a fresh mailer:

```php
// In your plugin manager's register(Container $container) method:
$container['wwp.mailing.mailer'] = $container->factory(
    fn () => new \WonderWp\Component\Mailing\Gateways\MandrillMailer(MANDRILL_API_KEY)
);
```

This is a global change: every service that reads `wwp.mailing.mailer` after this point gets the new mailer. Services built with a closure, as in the [Quick start](index.md), read the key when they are first used, so they pick it up.

## Mandrill

`WonderWp\Component\Mailing\Gateways\MandrillMailer` sends through the Mandrill (Mailchimp Transactional) API. It needs the `Mandrill` client class, which the package does not install: `composer require mandrill/mandrill`.

- **Constructor**: `new MandrillMailer(string $apiKey)`.
- **Templates**: a body of the form `template::<template-name>` sends that Mandrill template (`/messages/send-template`) instead of an HTML body.
- **Extra API options**: the array given to `send($opts)` is merged into the API payload, for example `send(['message' => ['tags' => ['contact']]])`. `computeJsonPayload($opts)` returns the payload without sending it.
- **Limits**: attachments are not sent. Copies (`addCc()`, `addBcc()`) are sent as `cc`/`bcc` recipients, and `setReplyTo()` keeps the name when one is set. Tracking (`track_opens`, `track_clicks`) is off by default and `url_strip_qs` is on; pass `send(['message' => ['track_opens' => true]])` to re-enable it per email. A template is only used when the body **starts with** `template::<template-name>`; elsewhere in the body, that text is sent as-is.

## A fake mailer in tests

`WonderWp\Component\Mailing\Gateways\FakeMailer` sends nothing. It runs the same checks as the other mailers (recipient, subject, body), returns a `200` result when they pass and still applies the `wwp.mailer.send.result` filter. Give it to your service directly:

```php
$notifier = new \MyVendor\Plugin\Contact\Service\ContactNotifier(new \WonderWp\Component\Mailing\Gateways\FakeMailer());
```

Outside WordPress (unit tests), define a stub `apply_filters()` that returns its second argument.

## Writing your own mailer

Extend `WonderWp\Component\Mailing\AbstractMailer`: it stores the subject, the body and the recipients, and gives you the checks. You only write `send()`:

```php
<?php

namespace MyVendor\Plugin\Mail\Gateway;

use WonderWp\Component\Mailing\AbstractMailer;
use WonderWp\Component\Mailing\Result\EmailResult;

class AcmeMailer extends AbstractMailer
{
    public function __construct(private AcmeClient $client)
    {
        parent::__construct();
    }

    public function send(array $opts = [])
    {
        $error = $this->checkForValidationError($opts);
        if (!empty($error)) {
            return $this->returnValidationError($error); // code 400, filter applied
        }

        try {
            $answer = $this->client->send($this->getTo(), $this->getSubject(), $this->getBody());
            $result = new EmailResult(EmailResult::SuccessCode, EmailResult::MailSentMsgKey, $answer, [], null, $this);
        } catch (\Throwable $e) {
            $result = new EmailResult(500, EmailResult::MailNotSentMsgKey, null, [], $e, $this);
        }

        return apply_filters(static::SendResultFilterName, $result);
    }
}
```

`AcmeClient` stands for the client of your service. In `AbstractMailer`, each recipient is stored as an `[email, name]` pair, keyed by address; `getFrom()` returns `[email, name]`.

## Security considerations

- **Keep API keys out of the code and the database**: define them in `wp-config.php` or in the environment, as `MANDRILL_API_KEY` above.
- **Filter what goes into headers.** `AbstractMailer` stores addresses and names as given. If your gateway builds raw headers, remove line breaks first, as `WpMailer::filterEmail()` and `WpMailer::filterName()` do.
- **Keep the result small.** Don't put the full answer of the service in the `EmailResult` if it echoes the recipients: see [Reading the send result](02_Reading_the_send_result.md).

## See also

- [Sending an email](01_Sending_an_email.md) — the default mailer
- [Dependency Injection](../01_Dependency_Injection/index.md) — how the container works
- [Reference](90_Reference.md) — public API of the mailers
