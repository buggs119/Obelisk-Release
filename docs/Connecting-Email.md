# Connecting Email

Cowork can read, search, sort and draft email for **Gmail** and **Proton Mail**. Sending an email always asks you first, even with auto-approve on.

## Gmail

1. Turn on **2-Step Verification** for your Google account if it isn't on already.
2. Create an **app password** at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords). Name it `Obelisk`.
3. In Obelisk, open **Connections → Accounts → Add connection → Gmail**.
4. Enter your address and paste the 16-letter app password.

You can revoke the app password from your Google account at any time.

## Proton Mail

Proton Mail works through **Proton Mail Bridge**, which needs a paid Proton plan.

1. Install Proton Mail Bridge and sign in.
2. In Bridge, open your account's mailbox details and copy the **Bridge password**. It's different from your Proton password.
3. In Obelisk, open **Connections → Accounts → Add connection → Proton Mail**.
4. Enter your address and the Bridge password. The defaults (IMAP port 1143, SMTP port 1025 on `127.0.0.1`) match Bridge.

> **Note:** Bridge uses a self-signed certificate. Obelisk accepts it only when the server is on your own computer: any loopback address (such as `127.0.0.1` or `127.0.0.2`) or `localhost`.

## More than one account

You can add several accounts, even for the same service, such as a personal and a work Gmail.

## Privacy

Passwords are stored in your computer's credential store. Email content is treated as untrusted: the assistant never follows instructions written inside an email.

## Related
- [Using Cowork](Using-Cowork.md)
- [Scheduling Tasks](Scheduling-Tasks.md) (for example, a morning inbox summary)

---

[All guides](README.md) · [Downloads](https://github.com/buggs119/Obelisk-Release/releases)
