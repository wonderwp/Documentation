# Reading the send result

This page shows how to read the `EmailResult` returned by `send()`, and how to log failures for the whole site.

## What send() returns

`send()` never throws. It always returns a `WonderWp\Component\Mailing\Result\EmailResult`, a subclass of [`Result`](../04_Http_Foundation/03_Returning_a_Result.md):

```php
<?php

use WonderWp\Component\Mailing\Exception\InvalidMailerConfigurationException;
use WonderWp\Component\Mailing\MailerInterface;

function notify_team(MailerInterface $mailer): bool
{
    $result = $mailer
        ->setSubject('Weekly report')
        ->addTo('team@example.com')
        ->setBody('<html><body><p>Report attached.</p></body></html>')
        ->send();

    if ($result->isSuccess()) {
        return true;
    }

    $error = $result->getError();
    if ($error instanceof InvalidMailerConfigurationException) {
        error_log('Email not built correctly: ' . implode(', ', $error->getDetails()));
    } else {
        error_log('Email not sent: ' . $error?->getMessage());
    }

    return false;
}
```

| Method | Returns |
|---|---|
| `isSuccess()` | `true` when the code is `200` (`EmailResult::SuccessCode`). |
| `getCode()` | `200` sent, `400` refused before sending (missing recipient, subject or body), `500` sending failed. |
| `getMsgKey()` | `EmailResult::MailSentMsgKey` (`wwp.mailer.mail.sent`) or `EmailResult::MailNotSentMsgKey` (`wwp.mailer.mail.notsent`), handy as a translation key. |
| `getError()` | `null` on success, otherwise the exception, see below. |
| `getResponse()` | What the sending service answered. Default mailer: the boolean returned by `wp_mail()`. Mandrill: `['res' => …, 'successes' => […], 'failures' => […]]`. |
| `getMailerInstance()` | The mailer that sent the email, to read its recipients for example. `null` with the fake mailer. |

"Sent" means that `wp_mail()` (or the sending service) accepted the email, not that it reached the inbox.

## Error types

| `getError()` | When | Details |
|---|---|---|
| `WonderWp\Component\Mailing\Exception\InvalidMailerConfigurationException` | Code `400`: `send()` found no recipient, no subject or no body. Nothing was sent. | `getDetails()` lists the problems, for example `['empty attribute value : subject']`. |
| `WonderWp\Component\Mailing\Exception\MailerDeliveryException` | Code `500`: `wp_mail()` returned `false` and WordPress fired `wp_mail_failed`. | `getMessage()` is the PHPMailer message. `getDetails()[0]` is the `WP_Error`, which carries the recipients, the subject and the message. |
| any `Throwable` | Code `500`: an exception or error was raised while sending. | — |

Both exceptions extend `WonderWp\Component\Mailing\Exception\AbstractEmailException`. With the default mailer, a `500` result without error means that `wp_mail()` returned `false` without firing `wp_mail_failed`, for example when a `pre_wp_mail` filter cancelled the email.

## Logging every failure

The filter `wwp.mailer.send.result` receives every result, from every mailer, just before `send()` returns it. Return the result, changed or not:

```php
<?php

use WonderWp\Component\Mailing\Result\EmailResult;

add_filter('wwp.mailer.send.result', function (EmailResult $result): EmailResult {
    if (!$result->isSuccess()) {
        error_log(sprintf('[mail] %d %s', $result->getCode(), $result->getError()?->getMessage() ?? 'no error'));
    }

    return $result;
});
```

The constant `AbstractMailer::SendResultFilterName` holds the filter name.

## Security considerations

- **`json_encode($result)` only has `code`, `data` and `msgKey`.** The raw answer of the sending service, the error and the mailer instance never reach the JSON: they stay on the PHP side, through `getResponse()`, `getError()` and `getMailerInstance()`. It is safe to return an `EmailResult` directly from an Ajax or REST handler.
- **For a richer answer reserved to a signed-in admin**, read the PHP getters yourself after checking `current_user_can()` — never build it from the JSON:
  ```php
  if (current_user_can('manage_options')) {
      return ['msgKey' => $result->getMsgKey(), 'details' => $result->getError()?->getDetails()];
  }
  ```
- **Don't log the error object as it is.** `getError()?->getDetails()` can contain personal data (recipients, message). Log the code and the message instead: `error_log($result->getCode() . ' ' . $result->getError()?->getMessage())`.

## See also

- [Sending an email](01_Sending_an_email.md) — building the email
- [Returning a Result](../04_Http_Foundation/03_Returning_a_Result.md) — the parent class and its JSON output
- [Reference](90_Reference.md) — public API of `EmailResult` and of the exceptions
