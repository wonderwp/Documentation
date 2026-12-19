# Mailing

The `wonderwp/mailing` package gives your code a mailer object: set a subject, a body and recipients, call `send()`, and read the result.
The container already holds a ready-made mailer, built on `wp_mail()`: there is no mailer to write or register. Your code depends on `MailerInterface`, so the whole site can switch to another sending service without touching it.

## When to use it

- Your plugin sends emails: contact form notifications, confirmations, alerts to the site team.
- You want one place to switch the whole site to another sending service later (Mandrill, your own gateway).
- To send through an SMTP server, you don't need another mailer: configure WordPress itself, see [Sending an email](01_Sending_an_email.md).
- For a message shown in the WordPress admin, use [wonderwp/notification](https://github.com/wonderwp/Notification).

## Quick start

`composer require wonderwp/mailing` (PHP ^8.3, WordPress 7)

Create `includes/Service/ContactNotifier.php` in your plugin:

```php
<?php

namespace MyVendor\Plugin\Contact\Service;

use WonderWp\Component\Mailing\MailerInterface;

class ContactNotifier
{
    public function __construct(private MailerInterface $mailer)
    {
    }

    public function notify(string $name, string $message): bool
    {
        $html = '<html><body><p>' . esc_html($name) . ' wrote:</p><p>' . nl2br(esc_html($message)) . '</p></body></html>';

        return $this->mailer
            ->setSubject('New contact request')
            ->setFrom('noreply@example.com', 'My site')
            ->addTo('contact@example.com', 'Contact team')
            ->setBody($html)
            ->send()
            ->isSuccess();
    }
}
```

Then give it the mailer from the container, in your plugin manager's `register(Container $container)` method:
`$this->addService('contactNotifier', fn () => new ContactNotifier($container['wwp.mailing.mailer']));`

That's all. `send()` checks that the email has a recipient, a subject and a body, then calls `wp_mail()` and returns an `EmailResult`.

## Key concepts

- **Mailer** — an object implementing `MailerInterface`: subject, body, sender, recipients, then `send()`. The default one is `WpMailer`. → [Sending an email](01_Sending_an_email.md)
- **Container key** — `wwp.mailing.mailer` returns a new mailer each time you read it. Depend on it, not on a class. → [Sending an email](01_Sending_an_email.md)
- **HTML or plain text** — declare it (`setIsHtml()`), or a body that starts with an HTML tag is sent as HTML, any other body as plain text. → [Sending an email](01_Sending_an_email.md)
- **Send result** — `send()` never throws: it returns an `EmailResult`, with a code, a message key and the error, if any. → [Reading the send result](02_Reading_the_send_result.md)

## Configuration

- **Sending server, default sender** — the default mailer goes through `wp_mail()`: configure SMTP and the default sender with WordPress hooks (`phpmailer_init`, `wp_mail_from`) or an SMTP plugin. → [Sending an email](01_Sending_an_email.md)
- **Body** — the filter `wwp.mailer.setBody` receives every body given to the default mailer, to add a common layout for example. → [Sending an email](01_Sending_an_email.md)
- **Result** — the filter `wwp.mailer.send.result` receives every `EmailResult`, to log failures for example. → [Reading the send result](02_Reading_the_send_result.md)

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Sending an email](01_Sending_an_email.md) — recipients, sender, reply-to, HTML body, current limits of the default mailer
- [Reading the send result](02_Reading_the_send_result.md) — `EmailResult`, error types, logging failures
- [Overriding the mailer](03_Overriding_the_mailer.md) — rarely needed: send through Mandrill, a fake mailer in tests, or your own gateway
- [Reference](90_Reference.md) — container keys, hooks, public API
- [Upgrading](99_Upgrading.md) — `SwiftMailerMailer` removal, the minimal JSON result, narrower HTML detection

## See also

- [Dependency Injection](../01_Dependency_Injection/index.md) — the container that holds `wwp.mailing.mailer`
- [Http Foundation](../04_Http_Foundation/index.md) — `Result`, the parent class of `EmailResult`
- [Services](../../02_Creating_a_plugin/04_Services/index.md) and [Plugin manager](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md) — how services plug into a plugin
- [wp_mail() reference](https://developer.wordpress.org/reference/functions/wp_mail/) — what the default mailer calls
