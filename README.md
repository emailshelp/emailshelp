### Emails.help — verified email settings, cited to the provider's own docs

We check the email settings that apps and libraries ship with against providers' own documentation and live DNS, and send fixes upstream.

**Accepted upstream**
- Thunderbird ISPDB — removed configs for closed or moved mail services: [goo.jp](https://github.com/thunderbird/autoconfig/pull/221), [pdx.edu](https://github.com/thunderbird/autoconfig/pull/222), [studenti.univr.it](https://github.com/thunderbird/autoconfig/pull/223)
- PHPMailer — [Gmail example: Sent copy and port](https://github.com/PHPMailer/PHPMailer/pull/3399)
- nodemailer — dead service presets [removed](https://github.com/nodemailer/nodemailer/commit/1054218), GoDaddy [moved to port 465 with TLS](https://github.com/nodemailer/nodemailer/commit/4b0a14f)
- FairEmail — [cox.net moved to Yahoo settings](https://github.com/M66B/FairEmail/commit/052893f93263b84a601ea338ee9db88f93eab8d0)

**Open data**
- [email-providers](https://github.com/Emails-help/email-providers) — IMAP/SMTP settings and autoconfig files, CC BY 4.0
- [smtp-bounce-codes](https://github.com/Emails-help/smtp-bounce-codes) — SMTP reply and enhanced status codes explained
- [emails-help on npm](https://www.npmjs.com/package/emails-help)

[emails.help](https://emails.help) · contact@emails.help
