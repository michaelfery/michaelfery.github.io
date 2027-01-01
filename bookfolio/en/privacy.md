---
layout: prose
lang: en
title: "Bookfolio Privacy Policy"
description: "What the Bookfolio app does with your data. Short answer: no Bookfolio server; your library is on your phone, plus Android's backup, Google Drive if you turn sync on, and telemetry only if you turn it on."
permalink: /bookfolio/en/privacy/
translation_key: bookfolio-privacy
---

# Bookfolio Privacy Policy

*Last updated: 1 January 2027*


Bookfolio is a reading tracker. This page describes what it does with your
data. It is longer than we would like, because the app talks to Google in
several ways, and each one deserves a plain sentence.

---

## In one sentence

**There is no Bookfolio server and no Bookfolio account.** Your library lives
on your phone. Copies of it leave the phone in three cases: Android's own
backup, which is on by default; Google Drive sync, if you turn it on; and
telemetry, if you turn it on, which does not contain your books. To find a
book, its details and its cover, the app sends your search terms, or the
book's ISBN, title and author, to public catalogues: Google Books first, then
those listed below. And if you share a book's web page with it, it reads that
page.

---

## What the app stores, and where

Everything is stored **locally on your device**, in files that only Bookfolio
can read:

| Data | Where |
|---|---|
| The books you add: title, authors, publisher, year, ISBN, categories, summary, cover address | local database (`bookfolio.db`) |
| Your reading: status (To Read, Reading, Read, DNF), start and finish dates, page progress, rating, notes, wishlist, owned | same database |
| Your collections | same database |
| Your loans: the person's name, as you type it or pick it from your contacts, and the dates of the loan and the return | same database |
| Your activity log | same database |
| Your recent searches | same database |
| Your settings: theme, accent colour, reminders, yearly goal, telemetry choices | local preferences (`bookfolio_prefs.xml`) |
| The Google authorization token, if you connected Google | an encrypted store, separate from the files above |
| Cover images, once downloaded | the app's image cache |

None of this is transmitted to the author of the app, nor readable by him.

---

## What leaves the device, and when

Eight cases. The first is not triggered by you, which is why it comes first.

**Android's automatic backup.** Android copies `bookfolio.db` and
`bookfolio_prefs.xml` to the backup space attached to your Google account, as
it does for the other apps on your phone, and it carries them across when you
transfer to a new device. That is what gives you your library back when you
reinstall the app or change phones.

- **Android does it, not Bookfolio.** The app only declares which files are
  worth backing up. The Google authorization token is not among them.
- **It is encrypted with your device lock code**, since Android 9. Google
  holds the copy without being able to read it, and the author of Bookfolio
  has no access to it.
- **It is on by default, and you can turn it off**, in Android's settings,
  under Google then Backup, for the whole device or for Bookfolio alone.
  Settings › Sync & data › "Back up now" only asks Android to run the backup
  it would run anyway.

**Searching for a book.** When you type a title, an author or an ISBN, or scan
a barcode, the app sends the search terms to the **Google Books API**, and the
ISBN to **Open Library** when Google Books returns nothing. If the details
found are incomplete, the ISBN is also sent to Open Library and to the
catalogue of the **Bibliothèque nationale de France** (BnF), the French
national library. Requests to Google Books carry the app's package name and
signing certificate, which is how Google restricts the API key to this app;
they carry nothing about you. Cover images are then downloaded from Google
Books or, when it has none, looked up by ISBN at Open Library, the BnF, the
image server of a group of comics publishers (`bdi.dlpdomain.com`) and
**inventaire.io**. Barcode recognition happens on the device: no image or
video leaves it.

- **Some of these requests run in the background**, without any action from
  you: this is how the app looks for the cover or the type (novel, comic and
  so on) of the books you already have, by their ISBN.
- **After an import**, the file you choose is read on the device and sent
  nowhere. The app then completes the imported books from the same catalogues,
  by ISBN, or by title and author when the file gives no ISBN.
- **These services receive your IP address**, like any site you visit. The app
  does not send them your name, your notes, your dates or your rating of a
  book.

**A page you share with Bookfolio.** When you share a book's page from your
browser or another app, Bookfolio reads the shared text on the device. If it
contains the address of a web page, the app opens that page, once, to find the
ISBN, title, authors, publisher, publication date and number of pages.

- **The site of that page receives** your IP address, as when you visit it, and
  the app's name and version. Bookfolio sends no cookie and nothing about you,
  and follows no link on the page, other than a redirection made by the site.
- **Some sites are never read**: Amazon, Audible and Goodreads. For them, the
  app uses only the shared text.
- **The book is then looked up** in the catalogues above, by its ISBN or,
  failing that, by the shared title.
- **Nothing is read unless you ask**: the app opens only the page you share
  with it.

**Google Drive sync.** If you connect Google, the app asks for exactly one
authorization: `drive.appdata`, the private folder that Google Drive keeps for
each app. That authorization gives Bookfolio no access to the rest of your
Drive, and no identity data: not your name, not your e-mail address, not your
profile picture. Two things are written to that folder:

- a complete archive of your library and settings (`bookfolio.db` and
  `bookfolio_prefs.xml`), loans included, so that a new device can restore it;
- a per-book sync file: ISBN, status, dates, progress, rating, wishlist,
  owned, notes, type, genres, format, plus title, authors and cover address so
  that another device can recognise the book. It is merged in both directions
  between your devices. Loans are not in it.

The token that authorizes this is stored encrypted on the device.
Settings › "Disconnect Google account" deletes that token from this device; it
does not delete what is already in your Drive. To delete that, open Google
Drive's settings, Manage apps, and delete Bookfolio's hidden app data.

Bookfolio no longer writes to your Google Books shelves. That synchronization
was retired in April 2026.

**Telemetry, if you turn it on.** Bookfolio includes two Google libraries,
**Firebase Analytics** (which screens are opened, which features are used,
which version runs) and **Firebase Crashlytics** (crash diagnostics). Both are
**off by default**: the app ships with collection disabled, and nothing is
sent until you switch them on, during onboarding or in Settings › Sync & data.
You can switch them off at any time.

- **What the app sends**: the screens opened, the actions taken (book added,
  status changed, list shared, import finished, book lent or returned and so
  on), and orders of magnitude, such as the size range of your wishlist. Never
  a title, an author, an ISBN, a note, a search, or the name of a person you
  lend to or borrow from.
- **What Firebase adds on its own**: an identifier for this installation,
  linked neither to your name nor to your account; the device model and the
  Android version; purchases made in the app (product and price); and an
  approximate geographic area, derived from the masked IP address. The app
  never asks for your location.
- **Who sees it**: the author of the app, as statistics and crash reports, to
  know what to improve and what to fix.

What Firebase does with them, and for how long it keeps them, is governed by
Google's Firebase privacy policy. The advertising identifier is removed from
the app entirely, whatever you choose.

**A tip or the supporter badge.** Payment is handled by Google Play, not by
Bookfolio. You give your payment details to Google; the app never sees them.
Bookfolio receives only the confirmation that the purchase went through, and
reads your supporter status back from Google Play. What Google collects on
that occasion is covered by Google's own privacy policy.

**Something you share or export.** When you share a list or export your books,
the app prepares the text or the file on the device, then Android hands it to
the app or the location you choose. A shared list contains only titles,
authors, ISBNs and covers. The CSV export also contains your notes and dates.
For a book you lent, the app can prepare a short reminder message with the
title and the return date; you choose the app and the person, and Bookfolio
sends nothing itself.

**A review on the Play Store.** After a while, the app may offer once to rate
it. The exchange happens between your device and Google Play.

---

## Permissions, and why they exist

The ones you would see if you inspected the app:

| Permission | Reason |
|---|---|
| Camera | Scanning barcodes, only while the scanner is open. Optional: typing the ISBN finds the same book, and a device without a camera can install the app. |
| Notifications | Reading reminders (the book in progress, the wishlist, a weekly summary), off unless you turn them on, and the reminder that a lent or borrowed book is due back, on when you give a return date. All are local and can be turned off in Settings. |
| Internet, network state | Book search, cover images, reading a page you share, Google Drive sync, purchases, and telemetry if you turn it on. |
| Vibration | A short buzz when a barcode is read. |
| Google Play billing | Tips and the supporter badge. |

The advertising identifier permission that Firebase would normally add is
explicitly removed from the app.

---

## What Bookfolio does not do

- No ads, no ad network, no advertising identifier.
- No selling of data, and nothing sent to third parties beyond the cases
  described above.
- No Bookfolio account, no e-mail address asked for.
- No access to the device's location, your address book or your photos. If you
  pick a contact for a loan, Android shows the app that contact alone, and it
  keeps only the name. The camera
  shows only a live preview and records nothing. Only telemetry, if you turn
  it on, derives an approximate area from the IP address.
- No telemetry unless you turn it on.

---

## Children

Bookfolio is not directed at children under 13 and does not knowingly collect
data from them.

---

## Your rights

Your data is on your device and, if you chose so, in your own Google account.
You control it directly:

- **Access and correction**: everything is visible and editable in the app.
- **A person's name**: deleting a loan, or removing the book from your library,
  deletes it from the app. Backups already made keep it until the next one
  replaces them.
- **Deletion on the device**: uninstalling the app deletes the database, the
  preferences and the cache. If Android's backup is on, an earlier copy may
  survive until the next backup replaces it.
- **Deletion in Google Drive**: from Drive's settings, Manage apps, delete
  Bookfolio's hidden app data.
- **Telemetry**: switch it off in Settings; requests about data already sent
  to Firebase go through Google.

Apart from that telemetry, there is nothing to ask us for, because we hold
nothing.

---

## Changes

This policy changes when the app changes. The date at the top is
authoritative; the full history is in the project's repository.

## Contact

Write to [mferyapps@gmail.com](mailto:mferyapps@gmail.com).
