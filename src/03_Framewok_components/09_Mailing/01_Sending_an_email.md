# Sending an email

This page shows how to build and send an email with the default mailer, `WonderWp\Component\Mailing\WpMailer`, which calls `wp_mail()`.

## Getting a mailer

The container key `wwp.mailing.mailer` is a factory: each read returns a **new** `WpMailer`. Read it in your plugin manager and pass it to the service that sends emails, typed as `WonderWp\Component\Mailing\MailerInterface`:

```php
// In your plugin manager's register(Container $container) method:
$this->addService('contactNotifier', fn () => new ContactNotifier($container['wwp.mailing.mailer']));
```

A mailer keeps everything you set on it. If your service sends several emails with the same instance, call `reset()` first: it empties the subject, the body, the sender and every recipient.

## Building the email

All setters return the mailer, so you can chain them.

```php
<?php

use WonderWp\Component\Mailing\MailerInterface;

function send_booking_confirmation(MailerInterface $mailer, string $email, string $name): void
{
    $mailer->reset()
        ->setSubject('Your booking is confirmed')
        ->setFrom('bookings@example.com', 'Example bookings')
        ->addTo($email, $name)
        ->addTos(['team@example.com', ['manager@example.com', 'Manager']])
        ->addCc('archive@example.com')
        ->addBcc('audit@example.com')
        ->setReplyTo('help@example.com', 'Help desk')
        ->setBody('<html><body><p>See you soon.</p></body></html>')
        ->setAltBody('See you soon.');

    $mailer->send();
}
```

- **Recipients**: `addTo($email, $name = '')` adds one; `addTos(array)` adds several, each one an address or an `[address, name]` pair; `setTo(array)` replaces them all. The same goes for `addCc()`/`addCcs()`/`setCc()` and `addBcc()`/`addBccs()`/`setBcc()`. With the default mailer, adding the same `To` address twice keeps it once.
- **Sender**: `setFrom($email, $name = '')`. Without it, WordPress uses its default sender (`wordpress@your-domain`), which you can change with the `wp_mail_from` and `wp_mail_from_name` filters.
- **Subject and body**: `setSubject()` and `setBody()` are required: `send()` refuses an email without a recipient, a subject or a body, and returns a result with code `400`.
- **Attachments**: `addAttachment($path, $filename = null)` on the default mailer forwards the path to `wp_mail()`, under `$filename` when one is given. The path must always come from your code, never from a visitor's input: see "Security considerations" below.

## HTML or plain text

Declare the format instead of relying on the guess, whenever the body doesn't clearly start with a tag:

```php
$mailer->setBody('<p>Hello</p>')->setIsHtml(true);
```

Without `setIsHtml()`, the mailer guesses from the very start of the body only: a body that starts with `<!doctype html`, `<html` or `<body` (leading whitespace allowed) is sent as HTML; any other body, plain text. A tag written anywhere **else** in the body — for example by a visitor filling a text field — never switches the format.

`setAltBody()` sets the plain-text alternative of an HTML email; the default mailer sends it to PHPMailer.

To wrap every body in a common layout, use the `wwp.mailer.setBody` filter. It receives the body given to `setBody()`, and runs before the HTML guess:

```php
add_filter('wwp.mailer.setBody', function (string $body): string {
    if (str_starts_with(ltrim($body), '<')) {
        return $body;
    }

    return '<html><body style="font-family: sans-serif">' . $body . '</body></html>';
});
```

## Sending through SMTP

The default mailer only calls `wp_mail()`. To send through an SMTP server or a transactional service that offers SMTP, configure WordPress: an SMTP plugin, or a `phpmailer_init` hook. You don't need to replace the mailer.

```php
add_action('phpmailer_init', function (\PHPMailer\PHPMailer\PHPMailer $phpmailer): void {
    $phpmailer->isSMTP();
    $phpmailer->Host     = 'smtp.example.com';
    $phpmailer->Port     = 587;
    $phpmailer->SMTPAuth = true;
    $phpmailer->Username = SMTP_USER;     // constants defined in wp-config.php
    $phpmailer->Password = SMTP_PASSWORD;
});
```

## Security considerations

- **Escape what you put in an HTML body.** The mailer sends the body as you give it. Pass every value that comes from a visitor through `esc_html()` (or `esc_url()`, `esc_attr()`), as in the [Quick start](index.md).
- **Don't let visitors choose the recipient.** An address read from a form and passed to `addTo()`, `addCc()` or `addBcc()` turns your site into a relay for spam. Send to fixed addresses, or check the address against a list you control. A visitor's address belongs in `setReplyTo()`, after `is_email()`.
- **Header injection is filtered.** Line breaks, quotes, commas and angle brackets are removed from addresses, and line breaks from names, before they reach a header. The subject is cleaned by PHPMailer.
- **Attachment paths must come from your code.** `addAttachment($path)` sends whatever file is at `$path`; never build that path from a visitor's input, or it becomes an arbitrary file read.
- **Don't send the result to the browser as it is**: it can contain the recipients and the message. See [Reading the send result](02_Reading_the_send_result.md).

## See also

- [Reading the send result](02_Reading_the_send_result.md) — what `send()` returns
- [Overriding the mailer](03_Overriding_the_mailer.md) — rarely needed: another sending service
- [Reference](90_Reference.md) — every method of `MailerInterface`
