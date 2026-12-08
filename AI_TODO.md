# BeeCount AI & Quick-Capture TODOs

Feature flags live in `lib/config/ai_feature_flags.dart`.

## Implemented & Feature-Flagged
- [x] `enableQuickCaptureBarInEditor`: AI provider badge + capability indicators (`Text` / `Vision` / `Voice`) + Gallery / Camera / Voice quick bar in `TransactionEditorPage`.
- [x] `enableDraftPrefillFromEditor`: Prefill `TransactionEditorPage` form for review instead of auto-saving (separated from outside Quick Addition).
- [x] `enableReceiptConfirmDialog`: Receipt preview & confirmation dialog (`Cancel`, `Add Photo`, `Add More`, `Confirm`) + cancellable progress (`CancelToken`).
- [x] `enableModelCatalogBrowser`: Live Free / Paid / API / Loaded model selector in `AIProviderEditor` + quick presets (OpenRouter, Google Gemini, LM Studio, OpenAI).
- [x] `enableLmStudioSupport`: LM Studio `/api/v0/models` `ModelLoadState` (`loaded` / `unloaded`), auto-load ping, and local `max_tokens` caps.
- [x] `enableHomescreenAiWidget`: Android home-screen **AI Quick Expense** widget (`BeeCountAiCaptureWidgetProvider`, Camera / Gallery / Voice / AI Chat).

## Flagged False (Pending Test / Upcoming)
- [ ] `enableOpenRouterAudioChatFallback` & `enableVoiceCaptureInEditor` (`false`): Test end-to-end Voice → `BillInfo` extraction once OpenRouter audio credits ($0.50+) or `gemini-3.5-flash-lite` voice testing is ready.
- [ ] **TODO (`enableDeviceSttVoice`):** Android on-device `speech_to_text` → LM Studio / local LLM.
- [ ] **TODO (`enableLocalWhisperServer`):** Local Whisper server (`faster-whisper` / `whisper.cpp` on `:8000` via `adb reverse tcp:8000`).
- [ ] **TODO (`enableInAppOfflineWhisper`):** In-app offline Whisper (`whisper_flutter_new` + 16kHz mono WAV).
- [ ] **TODO (`enableOnDeviceGemma`):** On-device local mobile bill image extraction (evaluate & pick architecture when ready):
  - **Option 1 — Embedded MediaPipe / LiteRT Multimodal (`Gemma 3n` E2B/E4B via `flutter_gemma` or native `tasks-genai` channel):** Same runtime/models as Google AI Edge Gallery ("Ask Image"); true offline image→`BillInfo` JSON inside BeeCount's background queue on Android & iOS. Trade-off: ~2–3 GB model download, requires NDK `28.2.13676358` + 16 KB page alignment & higher RAM.
  - **Option 2 — Hybrid On-Device OCR + Small Text LLM (`google_mlkit_text_recognition >= 0.14.0` + `Gemma 1B/2B`):** Fast <1s receipt OCR → lightweight local text model structures `BillInfo` JSON. Trade-off: smaller footprint for mid-range phones, less visual context on messy/handwritten receipts.
  - **Option 3 — Hybrid Default + Optional VLM Download:** Ship ML Kit OCR + small text model as default, with optional `Gemma 3n` multimodal download for high-accuracy receipt parsing.
  - **Note on Google AI Edge Gallery (`google-ai-edge/gallery`):** Standalone showcase app (Intent API is only a conceptual proposal, not a stable background JSON IPC API, and Android-only); reuse its LiteRT-LM / MediaPipe runtime rather than depending on the external app.
