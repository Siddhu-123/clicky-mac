<a id="readme-top"></a>

<div align="center">

<h1>Clicky for macOS (Apple MLX Edition)</h1>

<p><b>A local AI cursor companion and autonomous agent for Apple Silicon Macs: it looks at your screen, points things out, and can run bounded desktop tasks.</b><br/>
Qwen-VL vision runs on-device through MLX; the agent runs a ten-step ReAct loop over nine desktop tools.</p>

<p>
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/MLX-Apple%20Silicon-000000?logo=apple&logoColor=white" alt="MLX on Apple Silicon" />
  <img src="https://img.shields.io/badge/PyQt6-6DA548" alt="PyQt6" />
  <img src="https://img.shields.io/badge/macOS-14%2B-000000?logo=apple&logoColor=white" alt="macOS 14 and later" />
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License MIT" />
  <img src="https://img.shields.io/badge/status-prototype-orange" alt="Status prototype" />
</p>

</div>

## Highlights

- **On-device vision.** MLX and mlx-vlm load Qwen-VL models into Apple Silicon unified memory; inference stays local after the first weight download.
- **Two ways to drive it.** Talk mode points and annotates with tagged model output, while agent mode runs shell, file, web and desktop tools through a bounded ReAct loop capped at 10 steps.
- **Retina-aware screen model.** `screen/capture.py` separates physical pixels, logical points and downscaled JPEGs so the overlay and cursor land in the right coordinate space.
- **Scoped macOS permissions.** `Clicky.app` has its own TCC identity, so Accessibility, Screen Recording and Microphone grants apply to the app rather than a terminal.
- **Local speech stack.** faster-whisper handles speech-to-text and Edge Neural TTS handles speech output, with a macOS `say` fallback.

## Features

- Talk mode: hold `Control + Option` to speak, or type into the HUD and press Enter; press `Esc` to cancel.
- Blue companion cursor that flies to a target on a curved path and dwells with a pulsing highlight.
- Whiteboard annotations drawn over apps: arrows, circles, labels and underlines from model output.
- On-device vision via MLX and Qwen-VL models, loaded into Apple Silicon unified memory.
- Agent mode with tools for zsh commands, project file read/write/list, web search, page fetch, AppleScript, clicks and typing.
- Local speech stack: faster-whisper for speech-to-text; Edge Neural TTS with a macOS `say` fallback.
- Model presets for Qwen2-VL 2B, Qwen2.5-VL 3B and 7B, plus a custom MLX-compatible model field.
- Packaged as `Clicky.app` with its own TCC identity so macOS permissions are scoped to the app.

## How it works

```mermaid
flowchart LR
  A["Hotkey or HUD input"] --> B["faster-whisper speech to text"]
  C["mss screenshot and Retina scaling"] --> D["MLX Qwen-VL vision model"]
  B --> D
  D --> E["Tagged actions from the model"]
  E --> F["Overlay annotations and blue cursor"]
  E --> G["AgentRuntime ReAct loop"]
  G --> H["Nine desktop tools"]
  H --> F
```

In talk mode the vision model answers with tagged actions such as `[POINT:...]`, `[ARROW:...]`, `[CIRCLE:...]`, `[LABEL:...]`, `[TYPE:...]` and `[UNDERLINE:...]`; `ui/overlay.py` renders them over the desktop. A screenshot is skipped in talk mode when the frontmost window title matches sensitive keywords (password managers, sign-in, banking and similar); this is a title keyword match only. In agent mode the model emits `Action: tool_name(...)` steps, and `AgentRuntime` parses them with a quote-aware scan and runs up to 10 steps with tools from `agent/tools.py`. Tool calls include shell commands in zsh and simulated clicks and keystrokes, so review the requested task.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| HUD panel, menu bar tray, settings dialog and blue companion overlay | ✅ Done | PyQt6 UI in `ui/` |
| Push-to-talk, Esc cancel, annotation markers and sensitive-title guard | ✅ Done | `hotkey.py`, `tutor.py`, `ui/overlay.py`, `companion_manager.py` |
| Local Qwen-VL inference through MLX | ✅ Done | `ai/mlx_engine.py`; first run downloads 4-bit weights |
| Speech stack | ✅ Done | `faster_whisper` STT; Edge or native macOS TTS |
| Agent mode tools and ReAct loop | ✅ Done | Nine tools, capped at 10 steps per run |
| App bundle and permission prompts | ✅ Done | `build_app.py`, `setup.py`, `launcher.c` |
| Unit tests | ✅ Done | `tests/test_clicky.py` covers config, tutor, screen capture and tools |
| Pointing accuracy with the small vision models | 🚧 In progress | 7B preset is more reliable but needs about 5.5 GB RAM |
| Sensitive-window detection | 🚧 In progress | Keyword match on the frontmost window title can miss windows |
| Stronger sensitive-window detection | ⏳ Planned | Possible next step from the known limitation in the project README |

## Quick start

Prerequisites: Apple Silicon Mac, macOS 14 or later (app bundle setting), Python 3.11 or later.

1. Clone the repo:

```bash
git clone https://github.com/Siddhu-123/clicky-mac.git
cd clicky-mac
```

2. Run `./run.sh`. The first run creates `.venv`, installs `requirements.txt` and builds `dist/Clicky.app`; later runs reuse both.

3. On first launch, MLX downloads the 4-bit model weights from Hugging Face and caches them under `~/.cache/huggingface/hub/`. Later inference is local.

4. Grant the macOS permissions you need: **Accessibility** for the global shortcut and clicks, **Screen Recording** for screen awareness, and **Microphone** for push-to-talk.

5. Optional: copy `.env.example` to `.env` to set defaults before launching.

`./run.sh --open` opens the built app through Finder; `./run.sh --raw` runs `python3 main.py` directly. `python3 main.py --check-permissions` prints permission status and exits.

<details>
<summary><b>Project structure</b></summary>

```
.
├── ai/          # MLX engine, screen locator, web search, provider base
├── agent/       # Agent ReAct runtime and desktop tools
├── audio/       # Capture, playback and STT/TTS providers
├── screen/      # Screenshot capture
├── ui/          # HUD, overlay, tray and settings dialog
├── main.py      # Startup and permission checks
├── companion_manager.py  # Tutor/agent state, annotations, speech
├── build_app.py         # Builds Clicky.app with a TCC identity
├── launcher.c           # Native launcher
├── run.sh               # Launcher: venv, app bundle, app/raw modes
├── config.py            # Settings file and environment overrides
├── requirements.txt     # Python dependencies
└── tests/               # Unit tests
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| Runtime | Python 3.11+ with MLX and mlx-vlm for Qwen2-VL inference on Apple Metal |
| UI | PyQt6 for the HUD, overlay and settings; pyobjc (Cocoa, Quartz) and pynput for macOS integration |
| Screen and audio | mss and Pillow for screenshots; sounddevice, soundfile and numpy for audio; faster-whisper and edge-tts for speech |
| Web and config | httpx for DuckDuckGo search and page fetch; python-dotenv for `.env` loading |
| Packaging | C launcher and a Python-built `Clicky.app` bundle; `setup.py` offers a py2app alternative |

## Configuration

- `.env` variable names: `MLX_MODEL`, `HOTKEY`, `EDGE_VOICE`. Settings are also saved to `~/.config/clicky/config.json`.
- Model presets shown in Settings: `Qwen2-VL-2B-Instruct-4bit` (default), `Qwen2.5-VL-3B-Instruct-4bit`, `Qwen2.5-VL-7B-Instruct-4bit`, or a custom identifier / local folder.
- Controls: hold `Control + Option` to talk; type in the HUD and press Enter; press `Esc` to stop speech or clear annotations; use the menu bar icon to toggle the HUD, switch modes or open Settings; the Talk / Agent button switches modes.

## Testing

- `python3 -m unittest tests/test_clicky.py` from an activated `.venv` runs the unit tests.
- `test_full_system.py` is a manual end-to-end audit of capture, inference, TTS, STT and GUI components.
- `test_mlx_inference.py` takes a real screenshot and reports inference timing.

## Known limitations

- Apple Silicon only; inference uses MLX / Metal.
- Pointing accuracy depends on the small 2B/3B vision model; the 7B option is more reliable but needs about 5.5 GB RAM.
- Agent mode runs shell commands and simulated clicks on your Mac; review what you ask it to do.
- Screenshots are processed on device, but the sensitive-window guard is a window-title keyword match and can miss some windows.

## Credits

The project describes itself as combining the tutor and pointing experience of [Clicky](https://clicky.foo) with Talk Mode and the autonomous agent features it calls HeyClicky Max.

## License

[MIT](LICENSE) © 2026 B S Siddhartha.

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
