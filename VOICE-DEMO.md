# Local AI Voice Studio · Free listening demo

[Download the original fictional synthetic narration (WAV)](voice-demo.wav).

This is a real two-clip Spanish narration generated locally using Qwen3-TTS. It is not a recording of a person, an imitation of a real person or a demonstration of a paid online voice API.

## Test evidence

| Item | Measured |
|---|---|
| Environment | Windows 11, NVIDIA RTX 4060, existing Python 3.12/Qwen3-TTS installation |
| Voice reference | VoiceDesign, 14.64 s, fictional speaker |
| Narration | 0.6B Base, two clips with an explicit 500 ms pause |
| Output | 8.82 seconds, PCM16 WAV, mono, 24 kHz |
| Peak | -4.47 dBFS, zero clipped samples |
| Generation | 48.97 s after dependency imports (not a benchmark across systems) |
| Network | Both models already downloaded; offline generation |

## Try the upstream tools for free

- [Official Qwen3-TTS repository and instructions](https://github.com/QwenLM/Qwen3-TTS)
- [Qwen3-TTS 0.6B Base model](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-0.6B-Base)
- [Qwen3-TTS VoiceDesign model](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign)
- [Official PyTorch installation](https://pytorch.org/get-started/locally/)

A fresh installation and other hardware have not been independently tested. A compatible NVIDIA GPU, local storage and initial model/dependency downloads are required. GPU hardware and electricity costs remain. The upstream models are free to download; no model weights or third-party packages are sold here.

## Full workflow / Flujo completo

The [Local AI Voice Studio kit](https://santiiolivera.gumroad.com/l/local-ai-voice-studio) includes the bilingual editing and setup guide, original CLI, scripts, generated reference, timing manifests and nine reproducible workflow tests.

Esta muestra se generó completamente en una PC Windows con una RTX 4060 y los modelos previamente descargados. Se diseñó una voz ficticia y se reutilizó como referencia para una narración de dos fragmentos. El kit completo agrega un flujo reproducible; no es un producto oficial de Qwen y no garantiza la misma calidad en otros equipos.

License: [Free demo terms](LICENSE.md).
