🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Mail Guard

### Your block list finally works everywhere.

*One block list for all Nextcloud Mail accounts and your own IMAP mailboxes.* ⚡

![Platform](https://img.shields.io/badge/Platform-OS_Independent-0078D6) ![License](https://img.shields.io/badge/License-AGPL--3.0-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-mailguard/)

---

## 📖 About GLX Mail Guard

### Your block list finally works everywhere

A block list on your own mail server only protects the mailboxes behind that server, but Nextcloud Mail also fetches mail from Gmail, web.de or your club's mailbox. GLX Mail Guard applies one block list to every account: all Nextcloud Mail accounts and your own mailboxes via IMAP.

### Runs by itself, deletes nothing

GLX Mail Guard checks the mailboxes regularly on its own and moves matches to the trash. Nothing is deleted for good, and for every mail it notes which account it came from. With your own mail server it can also block domains there via SSH.

### Works together with GLX Mail and GLX Spam Guard

Entries come from GLX Mail with a right-click in the spam folder. The Windows companion GLX Spam Guard keeps the same list on your PC, and blocks and releases sync in both directions.

### No guessing

The app does not rate mail and does not learn. It only moves what a person put on the list. GLX Mail Guard is a Nextcloud app under AGPL for Nextcloud 30 to 34.

---

## 📸 Overview & Screenshots

### 1️⃣ Overview with licence, accounts and running spam check

<p align="center"><img src="screenshots/01-overview.jpg" alt="Overview with licence, accounts and running spam check" width="850"></p>

### 2️⃣ Blocklist with summary from the mail server

<p align="center"><img src="screenshots/02-blocklist.jpg" alt="Blocklist with summary from the mail server" width="850"></p>

### 3️⃣ Settings and mail server connection over SSH

<p align="center"><img src="screenshots/03-settings.jpg" alt="Settings and mail server connection over SSH" width="850"></p>

### 4️⃣ Detailed built-in help

<p align="center"><img src="screenshots/04-help.jpg" alt="Detailed built-in help" width="850"></p>

---

## ✨ Features

- 🚀 **One list for all accounts:** Applies your block list to every Nextcloud Mail account and your own IMAP mailboxes.
- 🧩 **Works on external providers:** Also protects mailboxes at Gmail, web.de and others that your mail server never sees.
- ⚙️ **Runs by itself:** Checks the mailboxes regularly in the background.
- 🔒 **Trash, not delete:** Matches are moved to the trash; nothing is deleted for good.
- 📂 **Traceable:** Notes for every moved mail which account it came from.
- ⚡ **Server-side blocking:** With your own mail server it can also block domains there via SSH.
- 🎨 **Entries from GLX Mail:** Block senders with a right-click in the spam folder of GLX Mail.
- 🌍 **Syncs with GLX Spam Guard:** The Windows companion keeps the same list; blocks and releases sync both ways.
- 🛠️ **No guessing:** No rating and no learning: only what a person put on the list is moved.
- 📊 **Open source:** Nextcloud app under AGPL, for Nextcloud 30 to 34.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

### 🧭 Which of the four programs is right for you?

GLX Spam Guard, GLX MailGuard Server, GLX Mail Guard and GLX Mail Reload together make up the GLX spam protection. Each one runs in a different place:

| Program | Runs on | Made for | In short |
|---|---|---|---|
| 💠 **GLX Spam Guard** | Windows PC (Windows 10 or 11, 64-bit) | Anyone who wants to manage their own mail server (Plesk or Linux with Postfix) comfortably from a Windows PC | Blocks senders directly on the mail server via SSH, cleans up mailboxes, fetches the mail security report |
| 🖥️ **GLX MailGuard Server** | Your own mail server (Linux with Plesk and Postfix, PHP 8.2, MariaDB) | Anyone running their own mail server, also with customer domains, who wants to manage everything as a web app in the browser (GLX Browser, Chrome, Edge, Firefox or Safari, also on the phone) | Server blacklist and whitelist, domains and mailboxes from Plesk, rules, unblock requests, spam check and report |
| ☁️ **GLX Mail Guard** | Nextcloud 30 to 34 with the Nextcloud Mail app | Anyone who fetches accounts from Gmail, web.de, GMX or other providers in Nextcloud Mail | One block list for all accounts, mail from blocked senders goes to the trash |
| 🔄 **GLX Mail Reload** | Nextcloud 31 to 34 with the Nextcloud Mail app | Everyone using Nextcloud Mail | Shows new mail without reloading the page and copies the sender domain with a right-click |

### 🔗 How the four work together

- 💠 ⇄ ☁️ **Spam Guard and Mail Guard** sync their block lists in both directions. Whatever is blocked or released in one then shows up in the other.
- 💠 ⇄ 🖥️ **Spam Guard and MailGuard Server** work with the same block list on the mail server. Since MailGuard Server 0.2.6, Spam Guard can also connect to it directly: enter the address, sign in with the MailGuard account, allow access, no token needed.
- ☁️ ➜ 🖥️ **Mail Guard** can also block domains on the mail server via SSH. It uses the server script `spam-blacklist` that comes with Spam Guard. A block list from Nextcloud (TXT) can be imported into MailGuard Server.
- 🔄 ➜ 💠 **Mail Reload** puts the sender domain (`@example.com`) or the full address on the clipboard with a right-click in Nextcloud Mail. In Spam Guard you then block it with “Block from clipboard”.
- ✉️ **GLX Mail** (Windows and macOS): a right-click in the spam folder puts the sender on the server blacklist. It lands in Mail Guard and in MailGuard Server.

### 🗂️ 6 sections in the app

| Section | What you find there |
|---|---|
| 🏠 **Overview** | Licence and trial, number of accounts, entries in the block list, cleaned up in 7 days, “Go through all accounts now”, connection to Spam Guard |
| 🚫 **Block list** | All blocked addresses and domains with search, adding, removing, export and import |
| 📬 **Mailboxes** | Accounts from Nextcloud Mail and your own IMAP mailboxes, with connection test |
| 📊 **Report** | “What was cleaned up” for today, 7, 30 or 90 days with time, account, folder, sender, subject and match, plus the mail security report from the mail server |
| ⚙️ **Settings** | Interval, log retention, mail server via SSH, connection to GLX Spam Guard |
| 📖 **Help** | 16 chapters, right inside the app |

### 🧹 How GLX Mail Guard cleans up

- 📬 **All accounts:** every account in Nextcloud Mail (Gmail, web.de, GMX, club mailbox, your own mail server) and your own mailboxes via IMAP.
- ⏱️ **On a schedule:** every 15 minutes by default, at least 5. The app warns: below 15 minutes some providers (web.de, Gmail) will eventually lock you out.
- ⚡ **New mail:** when a mail from a blocked sender arrives, it is cleaned up in Nextcloud's next background run. Nextcloud Mail never waits for Mail Guard.
- 🔁 **Full run:** when new entries land on the block list, Mail Guard goes through all accounts and all folders once, because these senders may have been sitting in a subfolder for weeks.
- 🙈 **Never searched:** Trash, Sent and Drafts.
- 🗑️ **Trash instead of deleting:** matches are moved, nothing is deleted for good. For each mail the log notes which account it came from. Cleaned-up mails can be brought back.
- 🗓️ **Keep the log for:** number of days adjustable, 90 days by default.
- 🔘 **“Spam check” button** in the Nextcloud header bar, right on the Mail page. The result appears as a table per account.

### 📋 Where the block list comes from

| Source | How |
|---|---|
| ✍️ By hand | Add it in the app |
| 💠 GLX Spam Guard | Sync in both directions |
| ✉️ GLX Mail | Right-click in the spam folder, with the note from GLX Mail |
| 🖥️ Mail server | Fetch the list from your own mail server via SSH |
| 📥 Import | Read the block list from a file |

From outside, Mail Guard only accepts entries from Spam Guard and GLX Mail. It does not rate mail and does not learn: only what a person entered is moved.

### 🔗 Sync with GLX Spam Guard

- 🔑 In Spam Guard under “Connection” enter the Nextcloud address, sign in to Nextcloud once and confirm. Spam Guard gets its own app password and never sees your password.
- ⇄ Both sides can add and remove. If both happen, adding wins.

### 🖥️ With your own mail server

- 🧱 Optionally block domains on the mail server too, with an SSH key and without a password. The server then rejects the mails right at delivery. This needs the server script `spam-blacklist` from GLX Spam Guard.
- 📊 Summary from the mail server and mail security report: what the server blocked, the most frequent sender domains, SPF, DKIM and DMARC, and whether all services are running.

### 👥 Who sets what

- 🛠️ **Nextcloud administrator:** interval, log retention and the mail server.
- 👤 **Every user:** the block list and their own mailboxes.

### 🎨 Handling

- 🎨 Keeps the colours of your Nextcloud theme, everything in clear cards. Long lists such as Block list and Cleaned up are collapsed, search shows the matches.
- 📱 On phones and narrow screens a “Menu” button opens all sections, next to it you see where you are. The menu also works with the keyboard (Esc closes it).
- 🛡️ App icon: the red GLX shield, like GLX Spam Guard.
- 🌍 German and English.
- 🧪 Everything is unlocked for 7 days. After that Mail Guard keeps searching and reporting but no longer moves anything. You enter the GLX token in the overview.
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- Nextcloud 30 to 34
- Nextcloud Mail or IMAP mailboxes

---

## 🧪 Trial & License

- Try all features free for **7 days**.
- After that, the licence costs **€19.99**.

Licence token from [glx-tools.de](https://glx-tools.de). The app is licensed under the AGPL-3.0-or-later.

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-mailguard/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Mail Guard belongs to these GLX program groups:

**GLX Mail & spam protection** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-mail&type=repositories)
- [GLX Mail Server](https://github.com/Dreamdancer100/GLX-Mail-Server) – high-end mail server for your external mail accounts
- [GLX Mail Windows](https://github.com/Dreamdancer100/GLX-Mail-Windows) – mail client for Windows with calendar and address book
- [GLX Mail Postfach](https://github.com/Dreamdancer100/GLX-Mail-Postfach-Mailbox-) – your own GLX mailbox with calendar, address book and backup
- [GLX MailGuard Server](https://github.com/Dreamdancer100/GLX-MailGuard-Server) – self-hosted spam and mail protection for your mail server
- [GLX Spam Guard](https://github.com/Dreamdancer100/GLX-Spam-Guard) – spam filter for Windows with block and allow lists
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud app that keeps Nextcloud Mail up to date

**Nextcloud apps & helpers** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-nextcloud&type=repositories)
- [GLX Photo Manager](https://github.com/Dreamdancer100/GLX-Photo-Manager-Nextcloud-App-) – Nextcloud app that sorts and cleans up photo collections
- [GLX Fullscreen Apps](https://github.com/Dreamdancer100/Nextcloud-GLX-Fullscreen-Apps) – Nextcloud app: run apps in fullscreen
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud app that keeps Nextcloud Mail up to date
- [GLX Radio Nextcloud](https://github.com/Dreamdancer100/Nextcloud-GLX-Radio) – internet radio inside your Nextcloud
- [GLX Passwords](https://github.com/Dreamdancer100/GLX-Passwords) – Firefox password assistant for Nextcloud Passwords
- [GLX Senden An](https://github.com/Dreamdancer100/GLX-Senden-An) – Firefox add-on that sends images to your Nextcloud

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann.  
This app is licensed under the AGPL-3.0-or-later.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
