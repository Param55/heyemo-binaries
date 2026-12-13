# HeyEmo Binaries

Prebuilt programs and model packages that [HeyEmo](https://heyemo-admin.web.app) tools download on first use. Each HeyEmo install downloads only the file for its own platform and runs it on that computer.

## Origin

Every file here is an unchanged copy of a release from [leon-ai/leon-binaries](https://github.com/leon-ai/leon-binaries), built by the [Leon](https://github.com/leon-ai/leon) project (Louis Grenard and contributors). HeyEmo is built on Leon (MIT). Releases keep Leon's tag names, and each release has a `SHA256SUMS` file.

This repository is not affiliated with or endorsed by the Leon project or the projects below.

## Contents and licenses

Each package is distributed under the license of its original project:

| Release | Original project | License |
|---|---|---|
| `ffmpeg_*`, `ffprobe_*` | [FFmpeg](https://ffmpeg.org) | LGPL-2.1+ / GPL-2.0+ depending on build options ([legal](https://ffmpeg.org/legal.html)); source: https://ffmpeg.org/download.html |
| `opencode-*` | [opencode](https://github.com/sst/opencode) | MIT |
| `faster_whisper-*` | [faster-whisper](https://github.com/SYSTRAN/faster-whisper) and [Whisper](https://github.com/openai/whisper) | MIT |
| `chatterbox_onnx-*` | [Chatterbox](https://github.com/resemble-ai/chatterbox) | MIT |
| `qwen3_tts-*`, `qwen3_asr-*` | [Qwen3](https://github.com/QwenLM) | Apache-2.0 |
| `ultimate_vocal_remover_onnx-*` | [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui) | MIT |
| `ecapa_voice_gender_classifier-*` | [SpeechBrain ECAPA-TDNN](https://github.com/speechbrain/speechbrain) | Apache-2.0 |

Check each original project for its full license text and model terms.
