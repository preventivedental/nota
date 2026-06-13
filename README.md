# Nota

**A voice dictation app you actually own.** Speak into your iPhone, get clean text back, and send it exactly where you want it — your email, your cloud folder, your own files. No subscription. No vendor lock-in. No middleman reading your data. You bring your own transcription key, and the app does one thing well: turns your voice into text and routes it on your terms.

Nota was built by a solo practitioner who got tired of expensive, locked-down dictation systems that hold your workflow hostage. It's open source so you can read every line, change anything, and run it on your own terms. If you've been searching for a dictation tool that doesn't trap you in someone else's pricing model or send your words through a black box, this is for you.

---

## Why this exists

Most dictation software is built to keep you paying. The recognition lives on the vendor's servers, your transcripts sit in the vendor's cloud, and the moment you stop paying, the workflow you built your day around disappears. The accuracy is often mediocre, the customization is nonexistent, and you have no idea where your audio actually goes.

Meanwhile, the speech-to-text models released in the last couple of years are genuinely excellent — they handle accents, background noise, and specialized terminology far better than anything that shipped in a handheld recorder. They're available to anyone through a simple API, priced at pennies per recording. The technology to build a better tool than you can buy has been sitting in the open the whole time.

Nota connects those two facts. It's a thin, transparent layer between your voice and a best-in-class transcription model, with the output going wherever you decide — and nowhere you don't.

---

## What it does

You open the app and dictate. You can pause mid-thought, back up and re-record the last segment if you fumbled a sentence, and review the full recording before committing — nothing is saved or sent until you say so. When you commit, the audio is transcribed by the model of your choice and the resulting text is routed automatically to the destinations you've configured.

Every dictation is kept in a searchable on-device library, so you can pull up something you recorded last week by typing a word from it. The audio can be kept, archived, or deleted after transcription, your call.

### The recording experience

- **Pause and resume** as many times as you need — segments stitch together seamlessly on commit.
- **Back up** deletes your most recent segment so you can re-dictate just that piece, without scrapping the whole recording.
- **Review before commit** plays back the stitched audio with scrubbing and skip controls, so you verify before anything leaves the device.
- **Live timer and level meter** so you know it's listening.

### Transcription

- Powered by your choice of OpenAI speech model — `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, or `whisper-1` — selectable in settings, with a free-text field for any future model.
- You supply your own API key, stored in the iOS Keychain (hardware-encrypted), never in plaintext.
- Optional metadata footer on every transcript: date dictated, date transcribed, source file, transcript filename — useful for record-keeping and downstream automation.

### Routing — send it where you work

- **Email** via your own SMTP server (the app speaks SMTP directly over TLS, so it sends silently with no taps once configured) or via the system Mail composer.
- **Multiple outgoing addresses** with a tap-to-set default, and a per-dictation picker so you can route different recordings to different inboxes — and choose whether the audio file rides along.
- **Google Drive** auto-upload to a folder you pick, including shared drives. Drop transcripts into a folder your desktop automation already watches, and the rest of your pipeline runs itself.
- **Share sheet** to send any transcript or audio file anywhere iOS can reach — Files, Dropbox, Notes, whatever you use.

### Library

- Every committed dictation, with status, dates, and transcript.
- **Full-text search** across filenames and transcript contents.
- **Sort** newest-first or oldest-first.
- Re-transcribe, re-send, or share any past recording.

---

## Who it's for

Nota was built for a solo dental practice, but the workflow — speak, transcribe, route — is universal. It's a fit for anyone whose job involves turning spoken words into text they then need to file, send, or process:

- **Clinicians and healthcare workers** dictating notes between patients.
- **Lawyers and paralegals** capturing case notes, memos, and correspondence.
- **Researchers and academics** recording field observations, interview summaries, or thoughts on the move.
- **Journalists** transcribing interviews and drafting on the go.
- **Inspectors, surveyors, and field technicians** logging site notes hands-busy.
- **Writers** who think out loud and want a clean draft afterward.
- **Anyone** who finds typing on a phone slower than talking.

If your work has a "dictate it now, deal with it later" rhythm, Nota collapses that into one motion.

---

## A note on accuracy

The transcription quality is the reason this is worth doing. Modern speech models were trained on enormous, diverse audio datasets and handle the things that wreck older dictation tools: technical vocabulary, proper nouns, accents, imperfect phrasing, ambient noise. For specialized fields with their own jargon, the difference between a 2015-era recognizer and a current model is night and day. You will spend far less time correcting transcripts — often none at all — than you would with the dictation software bundled into most professional tools.

---

## Privacy and where your data goes

This matters, so here it is straight.

Nota is **bring-your-own-key**. Your audio is sent to the transcription provider (OpenAI) under your own account and their API terms, transcribed, and returned. Your transcripts and audio then go only to the destinations *you* configure — your SMTP server, your Drive folder, your share targets. There is no Nota server, no analytics, no telemetry, no third party in the middle. The developer never sees your data because there's nowhere for it to land but your own services.

Secrets — your API key, SMTP password, and Google token — live in the iOS Keychain, which is hardware-encrypted and isolated to the app. Everything that leaves the phone travels over TLS (encrypted in transit).

**For regulated fields:** if you're handling sensitive or protected information (for example, patient data under HIPAA, or client data under similar regimes), understand that "encrypted in transit" protects the data while it's moving, not after it arrives. Each vendor in your chain — the transcription provider, your email host, your cloud storage — handles stored data under its own terms. If your work requires a Business Associate Agreement or equivalent, that's an arrangement you make with each provider directly. This README is not legal advice, and you should confirm your specific configuration meets your obligations before routing sensitive content through it. The flexibility to point Nota at providers you *do* have agreements with is part of the design.

---

## How it's built

- **SwiftUI**, targeting iOS 17+.
- **No third-party SDKs or dependencies.** OAuth, SMTP, and the transcription API are all implemented directly on Apple's native frameworks (`AuthenticationServices`, `Network`, `URLSession`, `AVFoundation`). Nothing to audit but the standard library and the code in this repo.
- Audio is captured in segments and stitched with `AVMutableComposition`, which is what makes pause and back-up possible.
- Email uses a hand-rolled SMTP client over implicit TLS (port 465).
- Google Drive uses OAuth 2.0 with PKCE through the system browser; the refresh token lives in the Keychain.

It's deliberately not pretty. It's a tool. One input, clean output, routed your way — and it's small enough that one person can hold the whole thing in their head.

---

## Getting started

You'll need a Mac with Xcode, an iPhone, and an OpenAI API key. High level:

1. Clone the repo and open the project in Xcode.
2. Add a **microphone usage description** in the target's Info settings (required, or the app won't record).
3. Set your signing team and build to your device. A free Apple ID works for personal use (re-sign weekly); the $99/year Apple Developer Program enables a year-long signature and TestFlight distribution to others.
4. Launch the app, open **Settings**, and paste your OpenAI API key.
5. Optionally configure your SMTP server, outgoing addresses, and Google Drive destination.
6. Dictate.

For Google Drive, you'll create a free OAuth client ID in Google Cloud Console (one-time, ~5 minutes) and drop it into the project — full steps are in the setup notes. SMTP works with any provider that supports TLS on port 465.

---

## Roadmap ideas

These are sketches, not promises — the app is intentionally minimal and stays that way unless a feature earns its place:

- Apple Watch companion for hands-free capture.
- Profiles for routing different categories of dictation to different destinations.
- Server-side relay for fully hands-free, zero-tap email.

---

## Contributing

Issues, forks, and pull requests are welcome. If you've adapted Nota for a different field or workflow, that's exactly the point — open an issue and tell others how. The goal is to help people who are stuck with tools that don't serve them realize they can build something that does.

---

## License

Released under the MIT License. Use it, change it, ship it, build your practice or your business on it. It's yours.

---

*Nota started as one person solving one problem in an afternoon. If it solves yours, that's the whole idea.*
