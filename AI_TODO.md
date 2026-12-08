# BeeCount AI & Quick-Capture TODOs

Feature flags live in `lib/config/ai_feature_flags.dart`.

## Implemented & Feature-Flagged
- [x] `enableQuickCaptureBarInEditor`: AI provider badge + capability indicators (`Text` / `Vision` / `Voice`) + Gallery / Camera / Voice quick bar in `TransactionEditorPage`.
- [x] `enableDraftPrefillFromEditor`: Prefill `TransactionEditorPage` form for review instead of auto-saving (separated from outside Quick Addition).
- [x] `enableReceiptConfirmDialog`: Receipt preview & confirmation dialog (`Cancel`, `Add Photo`, `Add More`, `Confirm`) + cancellable progress (`CancelToken`).
- [x] `enableModelCatalogBrowser`: Live Free / Paid / API / Loaded model selector in `AIProviderEditor` + quick presets (OpenRouter, Google Gemini, LM Studio, OpenAI).
- [x] `enableLmStudioSupport`: LM Studio `/api/v0/models` `ModelLoadState` (`loaded` / `unloaded`), auto-load ping, and local `max_tokens` caps.

## Flagged False (Pending Test / Upcoming)
- [ ] `enableOpenRouterAudioChatFallback` & `enableVoiceCaptureInEditor` (`false`): Test end-to-end Voice → `BillInfo` extraction once OpenRouter audio credits ($0.50+) or `gemini-3.5-flash-lite` voice testing is ready.
- [ ] **Next TODO (`enableHomescreenAiWidget`):** Add expenses directly from the Android home screen using a home-screen widget or quick-entry shortcut (Camera / Gallery / Voice).
- [ ] **TODO (`enableDeviceSttVoice`):** Android on-device `speech_to_text` → LM Studio / local LLM.
- [ ] **TODO (`enableLocalWhisperServer`):** Local Whisper server (`faster-whisper` / `whisper.cpp` on `:8000` via `adb reverse tcp:8000`).
- [ ] **TODO (`enableInAppOfflineWhisper`):** In-app offline Whisper (`whisper_flutter_new` + 16kHz mono WAV).
- [ ] **TODO (`enableOnDeviceGemma`):** On-device Gemma (`flutter_gemma`) + ML Kit OCR (`>= 0.14.0`) + Android 16KB / NDK `28.2.13676358` hardening.
