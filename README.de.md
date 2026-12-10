🌍 Sprachen: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Mail Guard

### Deine Sperrliste wirkt endlich überall.

*Eine Sperrliste für alle Nextcloud-Mailkonten und deine eigenen IMAP-Postfächer.* ⚡

![Platform](https://img.shields.io/badge/Platform-OS_Independent-0078D6) ![License](https://img.shields.io/badge/License-AGPL--3.0-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Neueste Version: [Releases](../../releases/latest)  
👉 Shop und Lizenzen: [glx-tools.de](https://glx-tools.de/product/glx-mailguard/)

---

## 📖 Über GLX Mail Guard

### Deine Sperrliste wirkt endlich überall

Eine Sperrliste auf dem eigenen Mailserver schützt nur die Postfächer hinter diesem Server, Nextcloud Mail holt aber auch Mails von Gmail, web.de oder dem Vereinspostfach. GLX Mail Guard wendet eine Sperrliste auf jedes Konto an: alle Konten in Nextcloud Mail und deine eigenen Postfächer per IMAP.

### Läuft von selbst, löscht nichts

GLX Mail Guard prüft die Postfächer regelmäßig von selbst und verschiebt Treffer in den Papierkorb. Endgültig gelöscht wird nichts, und zu jeder Mail wird notiert, aus welchem Konto sie kam. Mit eigenem Mailserver sperrt es Domains auf Wunsch auch dort per SSH.

### Zusammen mit GLX Mail und GLX Spam Guard

Einträge kommen per Rechtsklick im Spam-Ordner von GLX Mail. Das Windows-Gegenstück GLX Spam Guard führt dieselbe Liste auf deinem PC, Sperren und Freigaben gleichen sich in beide Richtungen ab.

### Kein Raten

Die App bewertet keine Mails und lernt nicht. Sie verschiebt nur, was ein Mensch auf die Liste gesetzt hat. GLX Mail Guard ist eine Nextcloud-App unter AGPL für Nextcloud 30 bis 34.

---

## 📸 Überblick & Screenshots

### 1️⃣ Übersicht mit Lizenz, Konten und laufendem Spam-Check

<p align="center"><img src="screenshots/01-overview.jpg" alt="Übersicht mit Lizenz, Konten und laufendem Spam-Check" width="850"></p>

### 2️⃣ Sperrliste mit Zusammenfassung vom Mailserver

<p align="center"><img src="screenshots/02-blocklist.jpg" alt="Sperrliste mit Zusammenfassung vom Mailserver" width="850"></p>

### 3️⃣ Einstellungen und Mailserver-Anbindung per SSH

<p align="center"><img src="screenshots/03-settings.jpg" alt="Einstellungen und Mailserver-Anbindung per SSH" width="850"></p>

### 4️⃣ Ausführliche eingebaute Hilfe

<p align="center"><img src="screenshots/04-help.jpg" alt="Ausführliche eingebaute Hilfe" width="850"></p>

---

## ✨ Funktionen

- 🚀 **Eine Liste für alle Konten:** Wendet deine Sperrliste auf alle Nextcloud-Mailkonten und deine eigenen IMAP-Postfächer an.
- 🧩 **Auch bei externen Anbietern:** Schützt auch Postfächer bei Gmail, web.de und anderen, die dein Mailserver nie zu sehen bekommt.
- ⚙️ **Läuft von selbst:** Prüft die Postfächer regelmäßig im Hintergrund.
- 🔒 **Papierkorb statt Löschen:** Treffer wandern in den Papierkorb. Nichts wird endgültig gelöscht.
- 📂 **Nachvollziehbar:** Merkt sich für jede verschobene Mail, aus welchem Konto sie stammt.
- ⚡ **Sperren auf dem Server:** Mit eigenem Mailserver kann Mail Guard Domains per SSH auch direkt dort sperren.
- 🎨 **Einträge aus GLX Mail:** Absender per Rechtsklick im Spam-Ordner von GLX Mail sperren.
- 🌍 **Abgleich mit GLX Spam Guard:** Das Windows-Gegenstück nutzt dieselbe Liste. Sperren und Freigaben werden in beide Richtungen abgeglichen.
- 🛠️ **Kein Raten:** Keine Bewertung, kein Lernen: Verschoben wird nur, was ein Mensch auf die Liste gesetzt hat.
- 📊 **Open Source:** Nextcloud-App unter AGPL, für Nextcloud 30 bis 34.

---

<!-- glx-inhalt:start -->
## 🔍 Was steckt drin

### 🧭 Welches der vier Programme ist für dich?

GLX Spam Guard, GLX MailGuard Server, GLX Mail Guard und GLX Mail Reload bilden zusammen den GLX Spamschutz. Jedes läuft an einer anderen Stelle:

| Programm | Läuft auf | Gedacht für | Kurz gesagt |
|---|---|---|---|
| 💠 **GLX Spam Guard** | Windows-PC (Windows 10 oder 11, 64 Bit) | Wer seinen eigenen Mailserver (Plesk oder Linux mit Postfix) bequem vom Windows-PC aus pflegen will | Sperrt Absender per SSH direkt auf dem Mailserver, räumt Postfächer auf, holt den Mail-Security-Bericht |
| 🖥️ **GLX MailGuard Server** | Eigener Mailserver (Linux mit Plesk und Postfix, PHP 8.2, MariaDB) | Wer einen eigenen Mailserver betreibt, auch mit Kunden-Domains, und alles als Web-App im Browser verwalten will (GLX Browser, Chrome, Edge, Firefox oder Safari, auch am Handy) | Blacklist und Whitelist des Servers, Domains und Postfächer aus Plesk, Regeln, Entsperranträge, Spam-Check und Bericht |
| ☁️ **GLX Mail Guard** | Nextcloud 30 bis 34 mit der App Nextcloud Mail | Wer in Nextcloud Mail Konten bei Gmail, web.de, GMX oder anderen Anbietern abruft | Eine Sperrliste für alle Konten, Mails gesperrter Absender wandern in den Papierkorb |
| 🔄 **GLX Mail Reload** | Nextcloud 31 bis 34 mit der App Nextcloud Mail | Alle, die Nextcloud Mail benutzen | Zeigt neue Mails ohne Neuladen der Seite und kopiert die Absender-Domain per Rechtsklick |

### 🔗 So spielen die vier zusammen

- 💠 ⇄ ☁️ **Spam Guard und Mail Guard** gleichen ihre Sperrlisten in beide Richtungen ab. Was in einem gesperrt oder freigegeben wird, steht danach auch im anderen.
- 💠 ⇄ 🖥️ **Spam Guard und MailGuard Server** arbeiten mit derselben Sperrliste auf dem Mailserver. Seit MailGuard Server 0.2.6 verbindet sich der Spam Guard auch direkt mit ihm: Adresse eintragen, mit dem MailGuard-Konto anmelden, Zugriff erlauben, ein Token ist nicht nötig.
- ☁️ ➜ 🖥️ **Mail Guard** sperrt Domains auf Wunsch per SSH auch auf dem Mailserver. Dafür nutzt er das Serverskript `spam-blacklist`, das mit dem Spam Guard kommt. Eine Sperrliste aus der Nextcloud (TXT) lässt sich im MailGuard Server importieren.
- 🔄 ➜ 💠 **Mail Reload** legt per Rechtsklick in Nextcloud Mail die Absender-Domain (`@beispiel.de`) oder die ganze Adresse in die Zwischenablage. Im Spam Guard sperrst du sie dann mit „Aus Zwischenablage sperren“.
- ✉️ **GLX Mail** (Windows und macOS): Ein Rechtsklick im Spam-Ordner setzt den Absender auf die Server-Blacklist. Das landet im Mail Guard und im MailGuard Server.

### 🗂️ 6 Bereiche in der App

| Bereich | Was du dort findest |
|---|---|
| 🏠 **Übersicht** | Lizenz und Probezeit, Zahl der Konten, Einträge in der Sperrliste, in 7 Tagen weggeräumt, „Jetzt alle Konten durchgehen“, Verbindung zum Spam Guard |
| 🚫 **Sperrliste** | Alle gesperrten Adressen und Domains mit Suche, Eintragen, Austragen, Export und Import |
| 📬 **Postfächer** | Konten aus Nextcloud Mail und eigene IMAP-Postfächer, mit Verbindungstest |
| 📊 **Bericht** | „Was weggeräumt wurde“ für heute, 7, 30 oder 90 Tage mit Zeit, Konto, Ordner, Absender, Betreff und Treffer, dazu der Mail-Security-Bericht vom Mailserver |
| ⚙️ **Einstellungen** | Takt, Aufbewahrung des Protokolls, Mailserver per SSH, Verbindung zum GLX Spam Guard |
| 📖 **Hilfe** | 16 Kapitel, direkt in der App |

### 🧹 So räumt GLX Mail Guard auf

- 📬 **Alle Konten:** jedes Konto aus Nextcloud Mail (Gmail, web.de, GMX, Vereinspostfach, eigener Mailserver) und eigene Postfächer per IMAP.
- ⏱️ **Im Takt:** Vorgabe alle 15 Minuten, mindestens 5. Die App warnt: Unter 15 Minuten sperren manche Anbieter (web.de, Gmail) irgendwann den Zugang.
- ⚡ **Neue Mail:** Trifft eine Mail eines gesperrten Absenders ein, wird sie beim nächsten Hintergrundlauf der Nextcloud weggeräumt. Nextcloud Mail wartet dabei nie auf den Mail Guard.
- 🔁 **Kompletter Durchlauf:** Kommen neue Einträge auf die Sperrliste, geht der Mail Guard einmal alle Konten und alle Ordner durch, denn diese Absender können schon seit Wochen in einem Unterordner liegen.
- 🙈 **Nie durchsucht:** Papierkorb, Gesendet und Entwürfe.
- 🗑️ **Papierkorb statt Löschen:** Treffer werden verschoben, nichts endgültig gelöscht. Zu jeder Mail steht im Protokoll, aus welchem Konto sie kam. Weggeräumte Mails lassen sich zurückholen.
- 🗓️ **Protokoll aufbewahren:** Dauer in Tagen einstellbar, Vorgabe 90 Tage.
- 🔘 **Knopf „Spam-Check“** in der Kopfleiste der Nextcloud, direkt auf der Mail-Seite. Das Ergebnis erscheint als Tabelle je Konto.

### 📋 Woher die Sperrliste kommt

| Quelle | Wie |
|---|---|
| ✍️ Von Hand | In der App eintragen |
| 💠 GLX Spam Guard | Abgleich in beide Richtungen |
| ✉️ GLX Mail | Rechtsklick im Spam-Ordner, mit dem Vermerk aus GLX Mail |
| 🖥️ Mailserver | Liste per SSH vom eigenen Mailserver holen |
| 📥 Import | Sperrliste aus einer Datei einlesen |

Der Mail Guard nimmt Einträge von außen nur vom Spam Guard und von GLX Mail an. Er bewertet keine Mail und lernt nichts dazu: Weggeräumt wird nur, was ein Mensch eingetragen hat.

### 🔗 Abgleich mit dem GLX Spam Guard

- 🔑 Im Spam Guard unter „Verbindung“ die Nextcloud-Adresse eintragen, einmal an der Nextcloud anmelden und bestätigen. Der Spam Guard bekommt ein eigenes App-Passwort, dein Kennwort sieht er nie.
- ⇄ Beide Seiten können eintragen und entfernen. Kommt beides zusammen, gewinnt das Eintragen.

### 🖥️ Mit eigenem Mailserver

- 🧱 Domains auf Wunsch auch auf dem Mailserver sperren, per SSH-Schlüssel und ohne Passwort. Dann weist der Server die Mails schon beim Einliefern ab. Voraussetzung ist das Serverskript `spam-blacklist` aus dem GLX Spam Guard.
- 📊 Zusammenfassung vom Mailserver und Mail-Security-Bericht: was der Server geblockt hat, die häufigsten Absender-Domains, SPF, DKIM und DMARC und ob alle Dienste laufen.

### 👥 Wer was einstellt

- 🛠️ **Administrator der Nextcloud:** Takt, Aufbewahrung des Protokolls und den Mailserver.
- 👤 **Jeder Benutzer:** die Sperrliste und seine eigenen Postfächer.

### 🎨 Bedienung

- 🎨 Behält die Farben deines Nextcloud-Designs, alles in klaren Karten. Lange Listen wie Sperrliste und Weggeräumt sind eingeklappt, die Suche zeigt die Treffer.
- 📱 Auf dem Handy und schmalen Bildschirmen öffnet ein Knopf „Menü“ alle Bereiche, daneben steht, wo du gerade bist. Das Menü geht auch mit der Tastatur (Esc schließt es).
- 🛡️ Programmsymbol: das rote GLX-Schild, wie beim GLX Spam Guard.
- 🌍 Deutsch und Englisch.
- 🧪 7 Tage ist alles freigeschaltet. Danach sucht und berichtet der Mail Guard weiter, verschiebt aber nichts mehr. Den GLX-Token trägst du in der Übersicht ein.
<!-- glx-inhalt:end -->

---

## 🧩 Systemanforderungen

- Nextcloud 30 bis 34
- Nextcloud Mail oder IMAP-Postfächer

---

## 🧪 Testzeitraum & Lizenz

- **7 Tage** kostenlos mit allen Funktionen testen.
- Danach **19,99 €** für die Lizenz.

Lizenz-Token über [glx-tools.de](https://glx-tools.de). Die App steht unter der AGPL-3.0-or-later.

---

## 🔗 Mehr zu diesem Produkt

👉 [glx-tools.de](https://glx-tools.de/product/glx-mailguard/)  
Support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 Die GLX Programmfamilie

GLX Mail Guard gehört zu diesen GLX Programmgruppen:

**GLX Mail & Spamschutz** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-mail&type=repositories)
- [GLX Mail Server](https://github.com/Dreamdancer100/GLX-Mail-Server) – Mailserver für deine externen E-Mail-Konten
- [GLX Mail Windows](https://github.com/Dreamdancer100/GLX-Mail-Windows) – E-Mail-Programm für Windows mit Kalender und Adressbuch
- [GLX Mail Postfach](https://github.com/Dreamdancer100/GLX-Mail-Postfach-Mailbox-) – dein eigenes GLX Postfach mit Kalender, Adressbuch und Sicherung
- [GLX MailGuard Server](https://github.com/Dreamdancer100/GLX-MailGuard-Server) – Spam- und Mailschutz für deinen eigenen Mailserver
- [GLX Spam Guard](https://github.com/Dreamdancer100/GLX-Spam-Guard) – Spamfilter für Windows mit Sperr- und Erlaubt-Listen
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud-App, die Nextcloud Mail aktuell hält

**Nextcloud-Apps & Helfer** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-nextcloud&type=repositories)
- [GLX Photo Manager](https://github.com/Dreamdancer100/GLX-Photo-Manager-Nextcloud-App-) – Nextcloud-App, die Fotosammlungen ordnet und aufräumt
- [GLX Fullscreen Apps](https://github.com/Dreamdancer100/Nextcloud-GLX-Fullscreen-Apps) – Nextcloud-App: Apps im Vollbild nutzen
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud-App, die Nextcloud Mail aktuell hält
- [GLX Radio Nextcloud](https://github.com/Dreamdancer100/Nextcloud-GLX-Radio) – Internetradio in deiner Nextcloud
- [GLX Passwords](https://github.com/Dreamdancer100/GLX-Passwords) – Firefox-Passwortassistent für Nextcloud Passwords
- [GLX Senden An](https://github.com/Dreamdancer100/GLX-Senden-An) – Firefox-Add-on, das Bilder per Rechtsklick in deine Nextcloud schickt

🔎 [Alle GLX Programme auf GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 Lizenz

Copyright © 2026 GLX Tools – Gordon Lehmann.  
Diese App steht unter der AGPL-3.0-or-later.

---

<div align="center">Mit ❤️ gemacht von **Dreamdancer100**</div>
