# Watapztrs for Android

[简体中文](README.md) | English

## Turn cross-language WhatsApp chats from copy-and-paste into smooth conversations

When a customer sends an inquiry in a foreign language, you copy it into a translator, read it, write your reply in your own language, translate it again, and paste it back. When someone sends a voice message, you replay it over and over to catch the key details. Once conversations pile up, half your time goes to switching apps and scrolling through history.

**Watapztrs brings bilingual reading, pre-send translation, voice transcription, and AI summarization into a single Android chat workspace.** Read incoming messages side by side with their translations, preview your reply before sending, and batch-process local chat history when reviewing older threads—so you can focus on customer requirements, pricing details, and next steps.

**Built for international trade, cross-border e-commerce, global customer support, and anyone using WhatsApp across languages every day.**

[**Download Android Release (v1.3.4)**](https://github.com/Hconk/Watapztrs-release/releases/latest) · [Direct APK Download (`Watapztrs-1.3.4.apk`)](https://github.com/Hconk/Watapztrs-release/releases/download/v1.3.4/Watapztrs-1.3.4.apk) · [All Releases](https://github.com/Hconk/Watapztrs-release/releases) · [Report an Issue](https://github.com/Hconk/Watapztrs-release/issues) · [Source Repository](https://github.com/OpenParallelUniverse/Watapztrs)

> Android 8.0 or later. Watapztrs is a third-party WhatsApp linked-device client and requires an existing official WhatsApp primary phone to link. Translation, speech transcription, and AI summarization require your own configured provider credentials; service fees and quotas are determined by each provider.

| Original & translation in one bubble | Transcription & translation under voice player | Unified chat list, previews & unread counts |
| :---: | :---: | :---: |
| <img src="docs/screenshots/bilingual-chat.png" alt="Original and translation in one bubble" width="250"> | <img src="docs/screenshots/voice-bubble.png" alt="Transcription and translation under voice player" width="250"> | <img src="docs/screenshots/chat-list.png" alt="Unified chat list, previews, and unread counts" width="250"> |

> Screenshots on this page are taken from an Android emulator development build of the upstream repository using offline demo contacts, messages, and local caches to illustrate the UI and entry points. Translations, transcriptions, and segment timestamps are sample data; batch translation and AI summary screenshots show confirmation screens, and the pairing code is an offline placeholder demo. Actual pairing, media transfer, and cloud API behavior should be verified against your device, account, and provider configuration, and UI details may change across releases. [View screenshot notes](docs/SCREENSHOTS.en.md)

## Fewer repetitive steps in your daily workflow

| Daily friction | How Watapztrs helps | Repetitive work reduced |
| --- | --- | --- |
| Copying every foreign message out to translate | In-bubble translation, auto-translate, original + translation side by side | Less app switching; compare text directly while reading |
| Unsure if a translated reply sounds right before sending | Pre-send preview, editing, multi-provider comparison, and AI Reply Assistant | Less pasting back and forth and rewriting across translator windows |
| Global customers speaking different languages | Per-chat provider and language overrides | Less changing global translation settings repeatedly |
| Hard-to-catch voice notes requiring full replays | Voice transcription, transcript translation, and timestamped playback | Jump straight from text to the exact audio segment |
| Tedious one-by-one translation for older chats | Batch translation for a single chat or all local text in the active account | Fewer manual taps and duplicate API calls |
| Scrolling back from the top before following up | In-chat incremental AI summary, Q&A details, and customer insights | Digest long threads and query local history before checking originals |
| Visual fatigue from long bilingual threads | Translation-only mode, separate font sizes, and light/dark themes | Customize the reading layout to your preference |

These gains come from cutting out manual steps; actual time saved depends on message volume, network conditions, and your chosen providers.

## 01 | Read foreign messages directly, verify the original anytime

Tap **Translate** on an incoming text bubble to view its translation, or enable auto-translation in chat settings so incoming messages visible on screen are translated with your selected provider.

- **Side-by-side bilingual view**: Original text and translation appear in the same bubble, making it easy to verify quantities, dates, and product names.
- **Translation-only mode**: Focus on the language you are most comfortable reading, and tap **Original** whenever you want to double-check—reducing clutter in long messages.
- **Tappable provider label**: Open re-translation options straight from the message bubble without copying text again.
- **Local cache**: Previously saved translations can be read again, even offline; translating new content still requires an active connection and provider call.

| Original and translation in one view | Translation-only view with quick original toggle |
| :---: | :---: |
| <img src="docs/screenshots/bilingual-chat.png" alt="Original and translation in one view" width="290"> | <img src="docs/screenshots/translation-only-chat.png" alt="Translation-only view with quick original toggle" width="290"> |

**Typical scenario:** A customer sends specifications, quantities, and delivery dates across several messages. You read through the conversation smoothly and cross-check key numbers against the original text without leaving the chat.

## 02 | Draft in your own language, inspect the translation before sending

After typing your message, **long-press the send button** to open the translation preview sheet, choose a target language and provider, and tap **Use this translation** to replace the composer text. You can still edit the result before sending.

- Defaults to English as the target language, or switch to any other target language.
- Compare phrasing across multiple configured and enabled providers before sending.
- **Translation Display & Sending** offers rules such as direct Chinese-to-English translation and pre-send confirmation prompts, which can also be overridden per chat.
- Messages sent via the preview flow retain your original pre-translation text and provider metadata in the local bubble so you can review what you wrote.
- **AI Reply Assistant**: Configure global rules under **Settings -> AI Auto Reply Assistant** or override rules per chat under **More -> AI Reply Assistant & Rules**. Generate bilingual reply drafts from recent history and business rules, switch tones (e.g., professional & thorough, concise & direct, polite decline), and edit both languages before sending.

| Long-press send to preview before using | Configure display and pre-send confirmation rules |
| :---: | :---: |
| <img src="docs/screenshots/composer-translation.png" alt="Long-press send to preview before using" width="290"> | <img src="docs/screenshots/translation-display-settings.png" alt="Configure display and pre-send confirmation rules" width="290"> |

**Typical scenario:** When replying with a quote or lead time, draft the full details in your native language first, check the translated amounts, units, and dates, and send once everything looks accurate. Translation is an aid—always verify critical commercial details line by line.

## 03 | Match the right translation setup to each customer and language

One global setting rarely fits every conversation. Under **More -> Chat Translation**, Watapztrs lets you set a specific provider, source language, target language, and auto-translation toggle for each chat, or keep following the global defaults.

| Translation option | How it works |
| --- | --- |
| Google Cloud, Microsoft Translator, DeepL, Yandex Cloud, Volcano Engine | Connect your own provisioned machine translation API |
| OpenAI, OpenRouter, DeepSeek, Qwen, GLM | Translate using your configured LLM API; OpenRouter lets one API key switch across multiple models |
| Custom compatible endpoints | Connect OpenAI-compatible APIs (including self-hosted models), with custom names and multiple saved profiles |
| Google Translate Web | Opens the web page from settings for manual paste; separate from automated API translation |

| Choose a translation provider as needed | Configure languages and display mode per chat |
| :---: | :---: |
| <img src="docs/screenshots/translation-providers.png" alt="Choose a translation provider as needed" width="290"> | <img src="docs/screenshots/conversation-translation.png" alt="Configure languages and display mode per chat" width="290"> |

For messages that need extra care, additional tools are available:

- **Multi-provider comparison**: Long-press a text bubble, select two or more providers, compare candidate translations side by side, and adopt the best one locally.
- **Glossary**: Save `source=target` term pairs per target language. Matching terms in the message body are passed to AI translation to keep product names, processes, and business terminology consistent.
- **Context for manual precision translation**: When enabled in model settings, manual precision translation can reference a limited set of related messages from the same chat to disambiguate pronouns and wording; auto-translation does not attach this context.
- **Language inspection & pivot translation**: Providers with catalog lookup support language checks; for single-message translation, you can pick an intermediate pivot language and confirm the two-step route. Supported languages and billing depend on each provider.
- **Per-provider enable toggle**: Disable a provider while keeping its saved configuration; existing compatible cached translations remain readable.

| Compare candidate translations on one message | Confirm pivot language and two-step route |
| :---: | :---: |
| <img src="docs/screenshots/translation-comparison.png" alt="Compare candidate translations on one message" width="290"> | <img src="docs/screenshots/translation-pivot.png" alt="Confirm pivot language and two-step route" width="290"> |

**Typical scenario:** Use a fast default engine for casual greetings, switch key customer threads to a configured AI provider with your glossary, and compare multiple outputs on critical messages without copying text between apps.

## 04 | Batch-translate chat history before following up

When taking over an older thread or checking back with a customer after a few days, there is no need to tap messages one by one.

- **Settings -> Translate All Chats** processes local text messages saved for the currently linked account.
- **Translate This Chat** in the conversation menu processes only local text messages in the current chat, including older messages not yet scrolled into view.
- Review the message count, providers to be used, and target languages before starting; track progress, failures, skips, and a stop control during execution.
- Valid existing local cache entries are reused to reduce duplicate API calls when resuming; disabled or unconfigured providers only attempt cache lookups.

| Review scope, providers & languages before starting | Enable or disable individual providers on demand |
| :---: | :---: |
| <img src="docs/screenshots/batch-translation.png" alt="Review scope, providers, and languages before starting" width="290"> | <img src="docs/screenshots/translation-service-toggle.png" alt="Enable or disable individual providers on demand" width="290"> |

**Why it helps:** Consolidates "select, copy, translate" into a single batch action so you can read through conversation history continuously. Processing applies to locally stored records and does not guarantee full WhatsApp server history retrieval; live API requests still consume provider quota.

## 05 | Listen, read, and jump to key moments in voice messages

When a customer sends a voice note while you are commuting, in a meeting, or somewhere noisy, transcribe it into text first and translate it as needed.

- **In-bubble playback**: Play, pause, and scrub the timeline; cached local audio can be replayed offline.
- **Transcript & translation in place**: Tap **Transcribe** to submit the audio, read the transcript directly below the voice bar, and translate the text into the chat's target language.
- **Timestamped segments**: When the provider returns timestamps, read segment by segment and tap to start playback from that exact moment to double-check a word or figure.
- **Cached results**: Reopening a chat loads existing transcriptions and compatible translations to avoid re-recognizing the same audio.
- **Resume iFlytek jobs**: If you close the sheet or a job is still running, return to the original message later to poll the saved task.

| View transcript and translation inside the voice bubble | Timestamped text segments with seek-to-play |
| :---: | :---: |
| <img src="docs/screenshots/voice-bubble.png" alt="View transcript and translation inside the voice bubble" width="290"> | <img src="docs/screenshots/voice-segments.png" alt="Timestamped text segments with seek-to-play" width="290"> |

Speech transcription is configured independently from text translation. Supported options include OpenAI, OpenRouter (GPT audio / Whisper), multiple named custom transcription endpoints, iFlytek Fast Transcription LLM, and iFlytek Standard File Transcription.

| Choose a dedicated transcription provider | iFlytek Fast credentials setup | iFlytek Standard credentials setup |
| :---: | :---: | :---: |
| <img src="docs/screenshots/speech-providers.png" alt="Choose a dedicated transcription provider" width="250"> | <img src="docs/screenshots/speech-xfyun-speed.png" alt="iFlytek Fast credentials setup" width="250"> | <img src="docs/screenshots/speech-xfyun-standard.png" alt="iFlytek Standard credentials setup" width="250"> |

**Typical scenario:** A client lists several requirements in a voice note—scan the transcript to grasp the main points, then jump directly to any uncertain segment to re-listen. Recognition accuracy, language coverage, and timestamp availability depend on the provider. Single voice files are limited to 16 MiB, and demo screenshots do not promise uniform results across all languages.

## 06 | Catch up on long conversations faster with AI summaries

A semi-transparent floating button inside the chat can be dragged and docked to the screen edge; tap it to expand quick actions. You can customize item order and pick the AI provider for summaries under **Settings -> Chat Quick Actions**.

Tap **AI Summary** manually to run a full or incremental summary for the current chat, or summarize across all local chats in the active account. Before sending, the confirmation screen displays the message count, destination service domain, and model.

- **In-chat summary card bubbles**: Per-chat summaries appear as system-style AI summary cards right inside the chat timeline, showing a concise digest that opens into a full detail sheet.
- **Incremental summaries**: Follow-up summaries build on the previous summary plus newly arrived messages, avoiding repeated re-reading of older history.
- **Conversation stats & AI Q&A details**: Tap a summary card to inspect message stats and stage indicators, or ask AI questions grounded in local chat history.

| Expand the floating quick-action menu in chat | Confirm scope, message count & target service first |
| :---: | :---: |
| <img src="docs/screenshots/chat-shortcuts.png" alt="Expand the floating quick-action menu in chat" width="290"> | <img src="docs/screenshots/ai-summary-scope.png" alt="Confirm scope, message count, and target service first" width="290"> |

**Why it helps:** Quickly get up to speed on dormant customers or long message chains before returning to the original messages to confirm requirements, quotes, and commitments. Summarization currently covers local text messages and allows selecting and copying the output; it is triggered manually and does not replace human judgment or automate customer replies.

## 07 | Chats, contacts, attachments, and notifications in one workflow

Beyond translation, Watapztrs covers the essentials of daily messaging:

- **Separate chat and contact views**: Browse message previews and unread counts, search contacts, save local notes, and open chats.
- **Customer profile & trade helpers**: Under **More -> Customer Details & Analysis**, maintain customer name, notes, country/region, time zone and local time, settlement currency, and customer tags; check Frankfurter reference exchange rates with built-in conversion; and run AI customer insights on demand.
- **Images, camera, and file attachments**: View incoming images, tap the `+` button in the composer for image, camera, or file attachments, and switch between the emoji panel and keyboard.
- **Message forwarding & receipts**: Long-press a message and tap **Forward** to open the target chat picker directly, with multi-select and range forwarding support; track sent, delivered, and read indicators (group receipts reflect when a member triggers a status; available history depends on primary phone sync).
- **Optional background notifications**: Enable in settings and grant notification permission; alerts display message counts only. Disabled by default, and delivery reliability depends on system background and battery-optimization policies.

| Contact search, creation & local notes | Image, camera & file attachment menu | Optional background message alerts |
| :---: | :---: | :---: |
| <img src="docs/screenshots/contacts.png" alt="Contact search, creation, and local notes" width="250"> | <img src="docs/screenshots/composer-attachments.png" alt="Image, camera, and file attachment menu" width="250"> | <img src="docs/screenshots/background-notifications.png" alt="Optional background message alerts" width="250"> |

## 08 | Comfortable reading for long sessions

Under **Settings -> Appearance**, switch between Light, Dark, or Follow System. UI font size and chat body font size can be adjusted independently with an instant preview of both original text and translation. Use bilingual view when verifying details, or translation-only mode for focused reading.

| Bilingual chat in Dark theme | Independent UI & chat font sliders with live preview |
| :---: | :---: |
| <img src="docs/screenshots/bilingual-dark.png" alt="Bilingual chat in Dark theme" width="290"> | <img src="docs/screenshots/font-settings.png" alt="Independent UI and chat font sliders with live preview" width="290"> |

## From download to your first bilingual chat

1. **Download and install.** Open the [latest release](https://github.com/Hconk/Watapztrs-release/releases/latest) and download `Watapztrs-<version>.apk` from Assets (currently `Watapztrs-1.3.4.apk`), or use the [direct v1.3.4 APK download](https://github.com/Hconk/Watapztrs-release/releases/download/v1.3.4/Watapztrs-1.3.4.apk). Requires Android 8.0 or later; the universal APK bundles `arm64-v8a`, `armeabi-v7a`, `x86_64`, and `x86` so no ABI selection is needed. Allow installation from the source when prompted, and verify checksums using `SHA256SUMS` on the release page (older releases up to `v1.2.0` used `chatbridge-universal.apk`).
2. **Link WhatsApp.** Open **Connect or Restore Session** in Settings, then scan the QR code from **Linked Devices** in official WhatsApp on your primary phone—or choose phone-number pairing code and complete linking on your primary phone.
3. **Configure a translation provider.** Go to **Settings -> Configure Translation Services**, enter your credentials, run **Test Connection**, and choose a default provider. Common language codes include `auto`, `zh-Hans`, `zh-Hant`, `en`, and `ja`.
4. **Test with one chat.** Add a test contact or enter a chat address using `+<country code><phone number>`, set the target language in Chat Translation, and try both bubble translation and long-press send preview.
5. **Add voice and AI as needed.** Configure your transcription provider and summary AI provider separately, then test voice transcription and manual summarization.

| Enter primary phone number with country code | Complete pairing on primary phone (offline demo code shown) |
| :---: | :---: |
| <img src="docs/screenshots/pairing-phone.png" alt="Enter primary phone number with country code" width="290"> | <img src="docs/screenshots/pairing-code.png" alt="Complete pairing on primary phone" width="290"> |

## What credentials do you need?

| Service type | Required credentials |
| --- | --- |
| Google Cloud, Microsoft Translator, DeepL | Translation API key for the platform, plus region or extra fields where required |
| Yandex Cloud, Volcano Engine | API key or access key, along with required resource fields such as Folder ID |
| OpenAI, OpenRouter, DeepSeek, Qwen, GLM, Custom compatible profiles | HTTPS endpoint URL, model ID, and API key; custom endpoints support custom names and multiple profiles |
| OpenAI, OpenRouter, or Custom compatible transcription | Audio-capable HTTPS API URL, actual model ID, and API key |
| iFlytek Fast Transcription LLM | AppID, API Key, and API Secret |
| iFlytek Standard File Transcription | AppID and SecretKey |

**Downloading the APK does not include third-party API quotas.** Pricing, language support, rate limits, and permissions are governed by each provider. Run **Test Connection** after configuration and test with non-sensitive text first. [View detailed setup guide (Chinese)](https://github.com/OpenParallelUniverse/Watapztrs/blob/main/docs/TRANSLATION.zh-CN.md)

## Good to know before you start

- **Data sent to providers**: Translation sends the text being translated to your chosen service, and manual transcription uploads the selected audio. When manual precision context or AI summary is used, relevant chat text is also sent to the selected service—review the on-screen confirmation before submitting. Translation and transcription credentials are stored separately, with keys encrypted via Android Keystore.
- **Local data**: Contact notes, message records, translations, and transcription caches live locally on the device; caching does not mean full offline functionality. Back up important local messages, settings, and session details before uninstalling.
- **Upgrades & in-app updates**: Official releases with matching package name and signing key can be installed over an existing version. Check for new releases, skip a version, or download and verify updates in-app under **Settings -> Check for Updates / Auto Check Updates**; release APKs starting from `v1.3.0` are named `Watapztrs-<version>.apk` (with compatibility for legacy `chatbridge-universal.apk` builds). If a signature mismatch occurs, keep the existing app and check **Settings -> About**; builds tagged `-ci.` may use a debug signing key.
- **Anonymous usage analytics**: Includes self-hosted Umami anonymous usage analytics covering screen visits and feature duration only (no chat contents or contacts). You can turn it off anytime under **Settings -> Anonymous Usage Analytics**.
- **Troubleshooting**: If translation fails, run **Test Connection** first and check credentials, model ID, language permissions, and remaining quota. If transcription is still running, return to the message later to check status. For missing notifications, verify notification permission and system battery optimization settings.
- **Feedback**: Include the version from **Settings -> About**, your Android version, and reproduction steps. Never post API keys, pairing codes, or customer chat contents in Issues.
- **Linked accounts**: Watapztrs is not affiliated with WhatsApp or Meta. WhatsApp may restrict accounts linked to third-party clients; consider testing with a separate test account first.

Quick-reply templates, to-do reminders, cross-device sync, and automated AI reception remain on the [development roadmap (Chinese)](https://github.com/OpenParallelUniverse/Watapztrs/blob/main/docs/ROADMAP.zh-CN.md) and are not part of the current release feature set.

## Spend your time on the conversation itself

If you switch between WhatsApp and translation apps all day, start with a single customer thread: **read one bilingual message, preview one translated reply, and transcribe one voice note.** Tackle the most repetitive steps first and see how much smoother chat and translation feel in one place.

[**Download Watapztrs and start your first bilingual chat →**](https://github.com/Hconk/Watapztrs-release/releases/latest)

[All Releases](https://github.com/Hconk/Watapztrs-release/releases) · [Report an Issue or Suggest a Feature](https://github.com/Hconk/Watapztrs-release/issues) · [View Source Code](https://github.com/OpenParallelUniverse/Watapztrs)
