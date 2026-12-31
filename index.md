---
title: Ofika privacy policy
---

# Privacy policy

*Last changed: 1 January 2027. Applies to Ofika for Android and desktop.*

**Your documents are yours.** There's no Ofika account, and Ofika itself doesn't track you or record how you use it.
On Android, a few parts made by Google send Google technical details about how they run (see "Google's parts" below).
Ofika has one small server, used only for documents you choose to share by link, which it can't read, and for crash
reports and reports about AI text you choose to send (see below).
Signing in with Google is optional (see below). Your documents are stored on your device, in Ofika's own folder, and stay there
unless you send them somewhere yourself.

## What leaves your device, and only when you choose to

- **Sharing and exporting.** When you share or export a document (PDF, Word and so on), it goes to the app
  or place you pick in the system's share sheet or save dialog.
- **Save to file.** A document opened from Drive, Files or a folder is saved back there when you choose
  File → Save to file.
- **Sync folder** (off unless you choose a folder). Ofika writes your documents into the folder you pick;
  if that's a Dropbox, Google Drive or OneDrive folder, that app uploads them under its own privacy policy.
- **Sign in with Google** (off unless you sign in). Your documents, presentations and spreadsheets are copied to an *Ofika* folder in your own
  Google Drive, and from there to your other devices signed in to the same account. Ofika asks Google for access
  only to the files it makes itself (not the rest of your Drive) and for your name and email address, which are kept
  on your device to show who is signed in. Everything goes directly between your device and Google, under Google's
  privacy policy; Ofika's server isn't involved and never sees it. Signing out stops the copying and withdraws Ofika's
  access; your documents stay on your device and in your Drive. You can also remove Ofika's access at
  myaccount.google.com → Security → Third-party apps.
- **Share with a link** (File → Edit together; off unless you share or open a link). The document, its title,
  page settings, comments, chat messages and later changes are stored on Ofika's server (Supabase, in Mumbai,
  India) so the people with the link can open and edit it at any time, online or offline. Everything is
  **end-to-end encrypted** on your device before it's sent, with a key that exists only in the link: the server
  holds encrypted bytes and can't read the document, its title or the chat. The server stores no name, email or
  account; it keeps only a random document number, hashes of the link's access tokens, and when each change
  arrived. Anyone with the link can open the document, so send it only to the people you mean to. Others see the
  name you give and where your cursor is while you're both in it. **Stop sharing** deletes the server copy;
  everyone keeps the copy on their own device.
- **Edit together nearby** (off unless you start or join). The document and your changes go directly to the
  people on your Wi-Fi, encrypted with a key made from the 6-digit code; nothing goes through Ofika's server. So
  that others can find it, the document's title and the name you gave are shown to devices on the same Wi-Fi
  while you share. The QR code holds this device's address on that Wi-Fi, the code and the title.
- **Dictation** uses your system's speech recognition (on Android, usually Google's speech service), which may
  send your voice to that provider under its policy. Ofika gets only the text back.
- **LanguageTool** (Review → Grammar → "Deeper check with LanguageTool", off until you turn it on). When on, the
  document's text (only the text, up to 18,000 characters, after a pause in typing) is sent to LanguageTool's free
  service (api.languagetool.org), which sends back grammar and style suggestions. Nothing else about you is sent.
  Turn it off for anything you wouldn't share with an online checker.
- **AI writing** (Review → AI writing). On Android phones with a built-in AI it runs on the phone, by Gemini Nano
  through Google's ML Kit: the text isn't sent anywhere, unless you report it (see below). The phone may download the AI model once, from Google. On a
  computer it uses Ollama, if you've installed it, at its local address (127.0.0.1): the text stays on the computer.
- **Thesaurus** (Review → Thesaurus, only when you open it). Similar words come first from WordNet, bundled with the
  app (nothing is sent for those). The word you look up is also sent to Datamuse
  (api.datamuse.com) for similar words and to Free Dictionary (api.dictionaryapi.dev) for its meanings; nothing
  else about you or your document. They see the request like any web visit.
- **Translate** (Review → Translate, only when you press translate). The words being translated are sent to
  MyMemory (api.mymemory.translated.net), which sends the translation back; nothing else about you. Don't
  translate anything you wouldn't share with a translation service.
- **Text from photo and Make a scan searchable** (Android). The picture or page is read on your phone by Google's
  on-device text recognition (part of Google Play services, which downloads it); it isn't uploaded.
- **Fonts** (only when you download one). Choosing a font that isn't on your device downloads it: from Google
  Fonts (fonts.googleapis.com and fonts.gstatic.com) for the 1,961 families listed in the app, or from the link you
  give (for example GitHub). Only the font's name is asked for; nothing about you or your documents is sent.
  Google or the link's site sees the request like any web visit. Fonts then stay on your device.
- **Check for updates** (desktop only, when you ask, or weekly if you turn that on). Ofika asks GitHub for the
  newest Ofika release. Nothing about you or your documents is sent; GitHub sees the request like any web
  visit. A download opens in your browser.

## Google's parts (Android)

Scanning, Text from photo and AI writing use Google's ML Kit. It sends Google technical details, over an encrypted
connection, to find faults and measure how it's used: the phone's make, model and Android version, the app's name and
version, identifiers for the device or this installation, how long a step took, the size of what was processed, the
settings used and any error codes. Google says it doesn't pass this to other companies. Your documents and pictures
aren't in it. Google explains it at
[developers.google.com/ml-kit/android-data-disclosure](https://developers.google.com/ml-kit/android-data-disclosure).

## What stays on your device

Your documents, their history, comments, folders and tags; your settings; spelling checks (your system's own
checker) and read aloud (your system's own voice); and the signature you draw with Insert → Signature.

## Crash reports (only if you choose to send one)

If Ofika crashes, it keeps a short note on the device and, next time it starts, asks whether to send it. The
report has the kind of error, where in Ofika's code it happened, the app version and the kind of device and
system (for example "Android 15, Pixel 8"); never any document text, names or other personal data. You can see
exactly what it says before choosing, copy it instead, or choose not to send it. Sent reports go to Ofika's
server and are used only to fix bugs.

## Reports about AI text (only if you choose to send one)

If AI writing gives you something offensive or wrong, you can tap "Report this text" under it. The report has the text
the AI wrote (which may include words from your document), the reason you pick, the tool you used, the app version and
the kind of device. It doesn't include what you typed or the rest of your document. You can see exactly what it says
before you send it. Sent reports go to Ofika's server and are used only to make AI writing safer and better.

## Permissions (Android)

- **Internet, Wi-Fi state and Wi-Fi multicast:** for sharing documents (by link, or with devices nearby),
  signing in with Google, sending a report you chose to send, and downloading a font you choose; nothing else.
- **Camera** (asked for the first time you tap Scan): only while the scanning screen is open, to show the page, find its
  edges and take the picture. That all happens on your phone, and the pictures stay there unless you save or send them
  somewhere yourself. Say no and everything else works; Scan then uses Google's scanner, which needs no permission from Ofika.
- **Use biometric:** only to unlock Ofika with the fingerprint or face the phone already knows, when you turn on
  View → App lock. Ofika never sees your fingerprint; the phone just says whether it matched.
- **All files access** (asked for only when you open Home → Files, and only if you tap Allow): so Files can list the
  PDF, Word, Excel, PowerPoint and text files on your phone in one place, and open and save them where they are.
  Ofika reads files to list them, to draw a small picture of their first page on your phone, and to open them, and
  changes a file only when you save to it; Files uploads nothing, and it doesn't look at your photos, music or
  other apps' data. Without it, everything else works, and you can still open any file through the system's picker.
  You can turn it off at any time in Android's Settings → Apps → Ofika → Permissions.

## Children

Ofika isn't made for children under 13, and doesn't knowingly collect personal information from them.

## Changes and contact

If this ever changes, this page will say so before the app does. Questions, or to ask for a report you
sent to be deleted: open an issue at
[github.com/DevadathanBijunath/ofika/issues](https://github.com/DevadathanBijunath/ofika/issues). Issues are public,
so please don't put anything private in one.
