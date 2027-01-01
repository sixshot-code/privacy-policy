---
layout: default
title: Privacy Policy for Chronicle
---
# Privacy Policy for Chronicle

**Effective date: 1 January 2027**

Chronicle ("the App") transcribes podcasts and audio and video files you add, labels who is speaking, remembers the voices of recurring speakers, and uses AI to help you tag, summarise and search what was said.

The App is published by **Deon O'Brien, Dubai, United Arab Emirates**, referred to below as "we" or "I". For privacy purposes I am the data controller for the limited processing described here.

This policy describes exactly what the App handles, what leaves your device, and what we never collect. **Because Chronicle can recognise people by their voice, please read section 3, which explains voiceprints.**

## Summary

- **No account is required.** There is no sign-up. We never ask for your name, email address or password.
- **We run no server for this App.** I operate no backend, database or account system for Chronicle, so I do not receive your library, transcripts or any information about you.
- **Your library stays on your devices**, and, if you use iCloud, syncs privately between your own devices through your Apple Account. We cannot see it. Downloaded audio and video are a local cache and are **never** synced.
- **Transcription runs on your device.** The App uses Apple's on-device speech recognition on iPhone and iPad and an on-device model on Mac. There is no cloud speech recognition.
- **Voiceprints are biometric data about other people**, such as podcast hosts and guests. They stay in your library and your private iCloud, you can delete one person's voiceprints or all of them at any time, and they are never sent to us or to anyone else (section 3).
- **AI runs on your device.** Tags, guest names and summaries use Apple's on-device model; no transcript text is sent to an AI service.
- **We operate no analytics, crash-reporting, tracking or advertising SDKs**, and the App shows no advertising.
- **We never sell, rent or trade your information.**

## 1. Information stored on your device

Everything the App creates or you add is stored locally on your device in the App's private storage and App Group container: your followed shows and episodes, downloaded audio and video, transcripts, speaker names and corrections, voiceprints and their short reference clips, tags, summaries, highlights and bookmarks, listening history and positions, the search index, and your settings.

Downloaded audio and video, the search index and the reference clips are a local cache on the device that made them. They are never synced and are excluded from backup.

The App also keeps a diagnostic log on your device: how long a screen took to respond, errors, and what was played and downloaded, with episode and podcast titles. It stays on your device unless you choose to copy or share it yourself. **Settings ▸ Support ▸ Report a Problem** attaches a report made from the end of that log to an email you can read, edit or discard before sending. Episode titles, podcast titles, people's names and voice matches are left out of it. It does include your device model and system version, your device's name, the names of connected audio devices, how many items are in your library, iCloud sync status, and the random identifier iCloud gives this App for your account.

**Keychain.** If you add a login for a private podcast feed, it is stored in your device's Keychain and sent only to that feed's own server over HTTPS. It is not synced or sent to us.

**Optional permissions.**

- **Contacts**, only when you choose "Find Photos" for a person. Names are matched against your contacts on your device; your contacts are never uploaded or stored by the App.
- **Photos (add only)**, to save a picture you take with the Screenshot button. The App cannot read your photo library.
- **Notifications**, for new-episode and transcript alerts. They are scheduled locally on your device.

## 2. iCloud sync

If iCloud is enabled, the App's library syncs through **Apple's CloudKit** into your own private iCloud container, so it appears on your other devices (iPhone, iPad, Mac and Apple Watch). That includes your followed shows, episodes, transcripts, speaker names, **voiceprints**, tags, summaries, highlights, bookmarks and your settings. That container belongs to your Apple Account and is governed by [Apple's Privacy Policy](https://www.apple.com/legal/privacy/). **We have no access to it** and no ability to read, export or recover its contents.

Downloaded media and reference clips do not sync (section 1).

## 3. Voiceprints (biometric data about other people)

**What they are.** When you confirm who a speaker is, the App stores a **voiceprint**: a numeric description of how that voice sounds (an embedding, a list of numbers). A voiceprint is stored together with the name of the speech model that made it, and prints from different models are never compared. The App uses voiceprints to recognise the same voice in later episodes, so a recurring host is named automatically.

**Whose voices.** They are the voices of podcast hosts, guests and other speakers in the audio you add. Those people are not users of the App and have not been asked. Voiceprints are therefore biometric information about third parties, and we ask you to use the feature only for audio you may lawfully process.

**Reference clips.** When you confirm a speaker, the App keeps one or more short audio clips of that voice, about 10 seconds each, so that a new speech model can recompute the voiceprint later. **The clips are stored only on the device that made them. They are never synced and never leave the device.** Voiceprints (the numbers) do sync through your private iCloud.

**Where they go.** Voiceprints and clips are never sent to me, to an AI provider or to any other third party. Matching runs on your device.

**Your controls.**

- **Delete a person** from your People list, which removes that person from your library.
- **Delete All Voiceprints** in Settings > Privacy & Data. This removes every voiceprint, and the reference clips are erased on every device as the deletion syncs. Speakers you have already named keep their names.
- **Delete All Podcasts and Transcripts** in the same place erases your whole library, including people and voiceprints.

## 4. What stays on your device

**Transcription** runs entirely on your device. On iPhone and iPad it uses **Apple's SpeechAnalyzer**; Apple manages its language assets, and the App does not send your audio to any server of mine or to a cloud speech service. On Mac it uses an on-device model. **Speaker separation and voice matching** also run on your device.

**On-device AI** (Apple Foundation Models) suggests tags, names likely guests from the title and notes, writes summaries, chapters and key moments, and answers questions about a transcript. This runs on your device. Each of these AI features has a Settings switch (Settings > AI) and can be turned off.

## 5. Information that leaves your device

### Podcast feeds, artwork and audio (core function)

When you follow a show or download an episode, your device contacts the show's feed address, the audio and image hosts it points to, and any ad or analytics redirect the publisher has put in the audio link. Those servers can see your IP address, the time and the file you requested, and may count a download. Each is governed by its own policy. We receive nothing.

### Podcast directory search

Searching for a podcast, and browsing top shows by country or category, sends your search words, or the country and category, from your device to **Apple's iTunes Search and charts service**, under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

### Speech-model downloads

The first time you use speaker recognition, the App downloads the model files it needs from the **Hugging Face** hosting service (a pinned, fixed set of files). The request reveals your IP address and the file name, and nothing from your library. See [Hugging Face's Privacy Policy](https://huggingface.co/privacy).

### Find Info about a person (optional, you start it)

On a person's page, "Find on Wikipedia" sends that person's **name** to **Wikipedia** to fill in a description and photo. It runs only when you tap it, the App warns you first, and it is meant for public figures only. See the [Wikimedia Privacy Policy](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy).

### Optional integrations

- **Markdown folder export** writes files only to a folder you choose.
- **Share, drop and paste** let you add links and files; links you add are fetched from their own servers.

### Network metadata

Any internet request reveals technical information (IP address, time, user-agent) to whoever receives it. The recipients are the servers named above. We do not store, analyse or use it for any purpose; each recipient handles it under its own policy.

## 6. Optional features in the separate Personal build (not on the App Store)

Everything in this section applies **only** to a separate "Personal" build of Chronicle for the Mac, iPhone and iPad that is not distributed through the App Store. The App Store version of Chronicle contains none of this code. If you use the App Store version, skip to section 7.

### YouTube

The Personal build can add YouTube videos to your library by downloading their audio with the open-source tool **yt-dlp**. To do that, your device contacts YouTube (Google) directly, and it checks **GitHub** and **PyPI** for updates to yt-dlp and its helper. Where you use SponsorBlock to skip sponsor segments, the App sends a short **hash prefix** of the video ID (four characters, not the video itself) to the community [SponsorBlock](https://sponsor.ajay.app) service, which cannot tell which video you meant from it.

### Connect Google (optional): your YouTube subscriptions

If you choose **Connect Google**, the App asks you to sign in with Google and to grant **read-only YouTube access** (the `youtube.readonly` scope) so it can list the channels you subscribe to.

- **What we read.** Only the list of channels you subscribe to: each channel's ID, name and thumbnail. We do not read your videos, playlists, watch history, comments, email or any other Google data, and we cannot change or post anything.
- **How it is used.** To show your subscriptions in the App so you can choose which channels to follow. The list is held while the App is in use and is not stored in your library or synced. A channel becomes part of your library only if you follow it.
- **Where it is stored.** The sign-in token Google issues is kept in your device's **Keychain** on that device only, not synced to iCloud. The App talks directly to Google; **I never receive your token or your subscriptions.**
- **Disconnect.** Choose **Disconnect Google** in the App to delete the token from your device. You can also revoke Chronicle's access at any time on Google's page, [security.google.com/settings/security/permissions](https://security.google.com/settings/security/permissions).
- **Deletion on request.** I hold none of this data, but if you ask, I will confirm and, within **30 days**, delete anything related to your YouTube API data that I hold. Write to the address in section 13.
- **Google's requirements.** The App uses **YouTube API Services**. By using this feature you agree to be bound by the [YouTube Terms of Service](https://www.youtube.com/t/terms), and Google's use of your data is governed by the [Google Privacy Policy](http://www.google.com/policies/privacy). The App's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including its Limited Use requirements: the data is used only to provide the feature described above, is not transferred to anyone, is not used for advertising, and is not read by people.

### Readwise (optional)

If you add your own Readwise access token, the App sends the highlights you choose to export (the highlighted text, your note, and the episode title and link) to **Readwise**, under your account and [Readwise's privacy policy](https://readwise.io/privacy). The token is stored in your device's Keychain.

## 7. What we never collect

- **No advertising, analytics, tracking or crash-reporting SDK** is part of the App, and nothing in it tracks you across other companies' apps or sites.
- **No account details**, email address, phone number or location.
- **No microphone recording.** The App transcribes audio and video files you add; it does not record through the microphone.
- **No copy of your library, audio, transcripts, voiceprints or reference clips** on any server of mine.
- **No access to your photo library or contacts** beyond what is described in section 1.

## 8. How we use information

Only to provide the features described above. I do not profile you, build advertising segments, or use anything from your library to train models.

## 9. Retention

Your library, voiceprints and settings stay until you delete them or delete the App. Downloaded media is removed according to the retention settings you choose (for example, played episodes are removed a day after you finish them), while transcripts, speakers and tags are kept. Reference clips stay until you delete the voiceprints or person they belong to, or the episode. Data held by a third party named in section 5 or 6 is kept under that party's own terms.

## 10. Your choices and your rights

- Turn off any AI feature in Settings.
- Delete a person, all voiceprints, or your whole library (section 3).
- Leave out iCloud by turning it off for the App in your device settings.
- Disconnect Google, and revoke access on Google's page (section 6).
- Remove a private feed login by removing that feed.

Depending on where you live (for example, the UK, EU or Australia), you may have rights to access, correct or delete personal information, to object to processing, and to complain to a data-protection authority. Because I hold no information about you, most of these rights are exercised directly in the App. To make a request, contact me at the address in section 13.

## 11. Security

Your data is protected by your device's own security, Apple's iCloud encryption, and the Keychain for secrets. Network requests use encrypted connections. **No method of electronic storage or transmission is completely secure**, and I cannot guarantee absolute security.

## 12. Children

Chronicle is not directed to children under 13, and we do not knowingly collect personal information from children.

## 13. Changes to this policy

If this policy changes materially, I will post the updated version at this address with a new effective date before the change takes effect. A new way the App handles data and an update to this policy ship together.

## 14. Contact

Questions about this policy, or a data-protection request: **chronicle.support@sixshot.app**

---

