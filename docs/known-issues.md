# Known issues

Bugs found in production and left unfixed on purpose. Each entry says what happens, why, and what a fix looks like. Remove an entry when its fix ships.

## KI-1: a notify message whose first 60 characters hold a line break is never emailed

Found 2026-12-17 on prod (event 41, message 5324). Not fixed; the message did not need an email.

**What happens.** An admin posts a message in the event's Messages box with Notify checked. The message saves and shows on the site, but no subscriber gets the email. The panel shows `Notified · 0 sent`. The prod log shows, for every subscriber:

```
alert delivery <id> attempt 1..5 failed: Invalid message subject.
alert delivery <id> exhausted after 5 attempts; marker=wmsfo_alert_exhausted
```

On 2026-12-17 all 35 verified subscribers failed this way within 22 seconds of the post.

**Why.** The `event.message_posted` email's subject is `Santa update: {{messagePreview}}` (`EmailTemplates.cs`, `Specs[EventMessage]`). `EmailTemplates.SubjectPreview` fills it with the first 60 characters of the trimmed body, line breaks included. A message that opens with a short line and then a blank line, such as `We did it! We've reached our fundraising goal!\n\nA huge TH...`, puts `\n\n` in the subject, and SES refuses a subject with a line break.

Status alerts (`event.status_changed`, `event.status_notified`) are not affected: their subject is fixed per template and the message body only goes in the email body.

**A second problem it exposed.** `AlertSender` runs every 5 seconds and retries a failed delivery on the next tick with no backoff, so a delivery uses all 5 attempts in about 20 seconds. Any SES error that lasts longer than that, a throttle included, exhausts every delivery for good.

**Fix.**
1. `SubjectPreview`: collapse every run of whitespace (line breaks included) into one space before cutting to 60 characters, and strip any other control characters. Add a test with a body that has `\n\n` inside the first 60 characters.
2. Consider a backoff for failed deliveries (for example, skip a row until `now() > last_attempt_at + 2^attempts * 30 s`), which needs a `last_attempt_at` column on `alert_delivery`.
3. Rows already exhausted stay unsent (`attempts = 5`). Re-sending them means resetting `attempts` and `last_error`, which is a manual, deliberate step, not part of the fix.

**Workaround until fixed.** Make the first 60 characters of a notify message a single line (no line break before character 60), or announce through a status change with notify, whose subject is fixed.

## KI-2: platform.md says Cognito mail uses Cognito's default sender; it does not

Found 2026-12-17. A documentation error only; nothing is broken.

`platform.md` (the decisions list, "Cognito pool mail through Cognito's default sender; SES is used only by the API") says the people pools send account emails (sign-up codes, password resets) through Cognito's default sender, which AWS caps at 50 emails a day. The live prod pool `wmsfo-prod` does not: its `EmailConfiguration` is `EmailSendingAccount: DEVELOPER`, source `identity/406santa.org`, from `Western Montana Santa Flyover <no-reply@406santa.org>`, configuration set `wmsfo-prod`. So account emails go through the account's SES (production access, 50 per second, 100,000 per day), and the 50-a-day cap does not apply. platform.md section 5 already reads this way ("Cognito pool mail is sent by Cognito under the identity policy above"); the decisions list line was not updated.

**Fix.** Correct the decisions list line in `platform.md` to say the people pools send through SES in DEVELOPER mode from the 406santa.org identity, and check the dev pool `wmsfo-dev` the same way before writing it down for both.
