### Emails.help — verified email settings, cited to the provider's own docs

We check the email settings that apps and libraries ship with against providers' own documentation and live DNS, and send fixes upstream.

**Accepted upstream**
- Thunderbird ISPDB — removed configs for closed or moved mail services: [goo.jp](https://github.com/thunderbird/autoconfig/pull/221), [pdx.edu](https://github.com/thunderbird/autoconfig/pull/222), [studenti.univr.it](https://github.com/thunderbird/autoconfig/pull/223)
- PHPMailer — [Gmail example: Sent copy and port](https://github.com/PHPMailer/PHPMailer/pull/3399)
- nodemailer — dead service presets [removed](https://github.com/nodemailer/nodemailer/commit/1054218), GoDaddy [moved to port 465 with TLS](https://github.com/nodemailer/nodemailer/commit/4b0a14f)
- FairEmail — [cox.net moved to Yahoo settings](https://github.com/M66B/FairEmail/commit/052893f93263b84a601ea338ee9db88f93eab8d0)
- Mailspring — [19 presets whose mail servers no longer exist](https://github.com/Foundry376/Mailspring/pull/3106), merged by the maintainer

**Under review** — Thunderbird [q.com](https://github.com/thunderbird/autoconfig/pull/225), [Windstream](https://github.com/thunderbird/autoconfig/pull/219) and [convert.py](https://github.com/thunderbird/autoconfig/pull/226), [MailCore 2](https://github.com/MailCore/mailcore2/pull/2024), [SendGrid Python](https://github.com/sendgrid/sendgrid-python/pull/1138), nodemailer [BOL](https://github.com/nodemailer/nodemailer/pull/1936), [AWS SES](https://github.com/awsdocs/aws-doc-sdk-examples/pull/8278), [curl](https://github.com/curl/everything-curl/pull/662), [EmailValidator](https://github.com/egulias/EmailValidator/pull/431), [Microsoft Graph](https://github.com/microsoftgraph/msgraph-sdk-javascript/issues/2045), [imap_tools](https://github.com/ikvk/imap_tools/issues/278) · [full list](https://emails.help/upstream-fixes)

**Open data**
- [email-providers](https://github.com/Emails-help/email-providers) — IMAP/SMTP settings and autoconfig files, CC BY 4.0
- [smtp-bounce-codes](https://github.com/Emails-help/smtp-bounce-codes) — SMTP reply and enhanced status codes explained
- [emails-help on npm](https://www.npmjs.com/package/emails-help)
- Dataset archived on [Zenodo (DOI)](https://doi.org/10.5281/zenodo.24760735), [Hugging Face](https://huggingface.co/datasets/emailshelp/email-provider-settings) and [Software Heritage](https://archive.softwareheritage.org/browse/origin/?origin_url=https://github.com/Emails-help/email-providers); listed in [awesome-opensource-email](https://github.com/Mindbaz/awesome-opensource-email)
- [Email provider shutdown tracker](https://emails.help/email-provider-tracker) with an Atom feed

[emails.help](https://emails.help) · contact@emails.help
