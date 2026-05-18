# WhisperWriter on Windows + NVIDIA RTX — install notes

Push-to-talk speech-to-text for Windows that injects transcribed text into the active window (Chrome, Notepad, Windows Terminal + WSL, VS Code, Discord, …). Runs **fully local** using `faster-whisper` (large-v3) on a CUDA GPU.

These are the notes from a real install on a Windows 11 + RTX 5070 Ti box. They document the exact gotchas hit, because the upstream README does **not** mention them and the project's pinned dependencies are old enough to break on a clean modern machine.

Upstream project: <https://github.com/savbell/whisper-writer>

---

## Target setup

- Windows 11 (any recent build)
- NVIDIA GPU with ≥6 GB VRAM (for `large-v3` fp16; less means smaller model)
- Recent NVIDIA driver (R550+ recommended for CUDA 12.9 runtime libs)
- ~5 GB free disk for venv + model cache

WSL is **not** needed for the STT service. The hotkey listener and the text-injection (`pynput`) both run on Windows host — they inject into whatever window has focus, which can be a Windows Terminal session running WSL inside. One install, works everywhere.

---

## Final architecture (what you end up with)

```
%USERPROFILE%\whisper-writer\
├── venv\                                       Python 3.11 venv
│   └── Lib\site-packages\
│       ├── faster_whisper\                     1.2.x
│       ├── ctranslate2\                        4.7.x  (uses cuDNN 9 + cuBLAS 12)
│       ├── nvidia\
│       │   ├── cublas\bin\cublas64_12.dll      ~98 MB
│       │   ├── cublasLt64_12.dll               ~638 MB ← big one
│       │   ├── cudnn\bin\cudnn64_9.dll         + cudnn_engines_*.dll
│       │   └── cuda_nvrtc\bin\nvrtc64_120_0.dll
│       ├── PyQt5\Qt5\bin\msvcp140.dll.bak      ← renamed (see Gotcha #4)
│       └── sitecustomize.py                    ← our DLL-path patch (Gotcha #6)
├── src\config.yaml                             our config (NOT in upstream)
├── run.py                                      → spawns src\main.py
└── …
```

Model cache (separate from repo): `%USERPROFILE%\.cache\huggingface\hub\models--Systran--faster-whisper-large-v3\` (~3 GB).

System integration:
- `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\WhisperWriter.lnk` — autostart at login
- Desktop shortcut + Start Menu shortcut (same launcher)

---

## Step-by-step install

### 1. Prerequisites

```powershell
python --version    # any (we will use py launcher to pick 3.11 below)
git --version
nvidia-smi          # confirm the GPU is detected
winget --version    # used to install Python 3.11 and VC++ Redist
```

### 2. Install Python 3.11 (do NOT try with 3.13)

Upstream `requirements.txt` pins `numpy==1.24.3`, `numba==0.57.0`, `PyQt5==5.15.10`, etc. — these have **no wheels for Python 3.13**, and source builds need MSVC. Install 3.11 alongside whatever you already have:

```powershell
winget install -e --id Python.Python.3.11 --silent --scope user
py -3.11 --version    # should print 3.11.x
```

### 3. Install VC++ Redistributable 14.51+ (CUDA 12.9 / cuDNN 9 require it)

```powershell
winget install -e --id Microsoft.VCRedist.2015+.x64 --silent
```

If you skip this, you will get crashes with **exception `0xc0000005` in `MSVCP140.dll` version 14.26**. See Gotcha #4.

### 4. Clone the upstream repo

```powershell
git clone https://github.com/savbell/whisper-writer.git $env:USERPROFILE\whisper-writer
cd $env:USERPROFILE\whisper-writer
```

### 5. Fix `requirements.txt` encoding (it ships as UTF-16)

```powershell
$req = "requirements.txt"
$content = Get-Content $req -Raw -Encoding Unicode   # Unicode = UTF-16 LE
$content | Out-File $req -Encoding ascii -NoNewline
```

If you skip this step pip will still kinda work because Python recent enough handles BOM, but tools that touch the file (your IDE, your diff viewer, sed) will be miserable. Just fix it.

### 6. Unpin `av` (no wheel for 3.11 at pinned version)

`av==11.0.0` is source-only on Python 3.11 Windows → would need MSVC Build Tools. Bump to a version with wheels:

```powershell
(Get-Content requirements.txt) -replace '^av==11\.0\.0$', 'av>=12,<14' | Set-Content requirements.txt
```

### 7. Create venv + install requirements

```powershell
py -3.11 -m venv venv
.\venv\Scripts\python.exe -m pip install --upgrade pip
.\venv\Scripts\pip.exe install -r requirements.txt
```

### 8. Upgrade GPU stack (faster-whisper + ctranslate2 + cuDNN 9 + cuBLAS)

The pins (`faster-whisper==1.0.2`, `ctranslate2==4.2.1`) target an older CUDA stack. Bump them and pull the matching NVIDIA runtimes as pip packages:

```powershell
.\venv\Scripts\pip.exe install --upgrade `
  "ctranslate2>=4.4" `
  "faster-whisper>=1.0.3" `
  "nvidia-cublas-cu12" `
  "nvidia-cudnn-cu12>=9,<10"
```

This pulls ~700 MB of NVIDIA DLLs into `venv\Lib\site-packages\nvidia\`. You do **not** need to install the CUDA Toolkit separately — pip wheels cover everything ctranslate2 needs at runtime.

### 9. Disable the stale PyQt5-bundled MSVCP140.dll (Gotcha #4)

```powershell
Rename-Item `
  -Path "venv\Lib\site-packages\PyQt5\Qt5\bin\msvcp140.dll" `
  -NewName "msvcp140.dll.bak"
```

### 10. Drop in `sitecustomize.py` so ctranslate2 finds the NVIDIA DLLs (Gotcha #6)

Create `venv\Lib\site-packages\sitecustomize.py` with the following content:

```python
"""Auto-register NVIDIA CUDA DLL directories so ctranslate2/faster-whisper can find them at runtime."""
import os

if os.name == "nt":
    _nvidia_root = os.path.join(os.path.dirname(__file__), "nvidia")
    if os.path.isdir(_nvidia_root):
        for _sub in os.listdir(_nvidia_root):
            _bin = os.path.join(_nvidia_root, _sub, "bin")
            if os.path.isdir(_bin):
                try:
                    os.add_dll_directory(_bin)
                except (OSError, AttributeError):
                    pass
                os.environ["PATH"] = _bin + os.pathsep + os.environ.get("PATH", "")
```

Python loads this automatically at interpreter startup, before any `import faster_whisper`. Skipping it gets you `RuntimeError: Library cublas64_12.dll is not found or cannot be loaded` the **first time you actually transcribe** (model load works, inference doesn't — see Gotcha #6).

### 11. Write the app config

Create `src\config.yaml` (NOT `config_schema.yaml`, which is the upstream defaults file). Adjust hotkey / language as needed:

```yaml
model_options:
  use_api: false
  common:
    language: fr            # or "en", or null for auto-detect
    temperature: 0.0
  local:
    model: large-v3         # tiny / base / small / medium / large-v3
    device: cuda
    compute_type: float16   # use int8 if your GPU has <6 GB VRAM
    condition_on_previous_text: true
    vad_filter: true

recording_options:
  activation_key: f9        # hold-to-record key — see Gotcha #7
  recording_mode: hold_to_record
  sample_rate: 16000
  silence_duration: 900
  min_duration: 200

post_processing:
  writing_key_press_delay: 0.005
  add_trailing_space: true
  input_method: pynput

misc:
  print_to_terminal: true
  hide_status_window: false
  noise_on_completion: false
```

⚠️ Config path is **relative**: `src/config.yaml`. The launcher must have its working directory set to the repo root or the config is silently ignored and you fall back to the upstream defaults (`base` model, `ctrl+shift+space`).

### 12. Smoke-test from the repo root

```powershell
cd $env:USERPROFILE\whisper-writer
.\venv\Scripts\python.exe -u run.py
```

First run downloads `large-v3` (~3 GB) into the HuggingFace cache. Subsequent runs reuse it. When the Start/Settings window appears:

1. Click **Start** (NOT the X — that quits, see Gotcha #5)
2. The window hides; a tray icon appears in the system tray (^ arrow next to the clock)
3. Focus a text field, hold **F9**, speak, release F9
4. Transcription is injected as keystrokes via `pynput`

### 13. Create shortcuts + autostart

PowerShell snippet that creates all three (Desktop, Start Menu, Startup):

```powershell
$wd = "$env:USERPROFILE\whisper-writer"
$shell = New-Object -ComObject WScript.Shell
foreach ($dir in @(
    [Environment]::GetFolderPath('Desktop'),
    "$env:APPDATA\Microsoft\Windows\Start Menu\Programs",
    "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup"
)) {
    $lnk = Join-Path $dir 'WhisperWriter.lnk'
    $s = $shell.CreateShortcut($lnk)
    $s.TargetPath       = "$wd\venv\Scripts\pythonw.exe"
    $s.Arguments        = 'run.py'
    $s.WorkingDirectory = $wd
    $s.WindowStyle      = 7    # Minimized
    $s.IconLocation     = "$wd\venv\Scripts\pythonw.exe,0"
    $s.Description      = 'WhisperWriter — push-to-talk STT'
    $s.Save()
}
```

`pythonw.exe` is the GUI-mode interpreter (no console window). Combined with `WorkingDirectory = repo root`, the autostart launches cleanly with our config and the sitecustomize patch.

---

## Gotchas (the why behind every step above)

### #1 — Pinned `requirements.txt` doesn't install on Python 3.13

`numpy==1.24.3`, `numba==0.57.0`, `Pillow==9.5.0`, etc. have no cp313 wheels and won't build from source without MSVC. **Use Python 3.11.**

### #2 — `requirements.txt` is shipped as UTF-16 LE with BOM

It works with pip, but every modern tool (your editor, your `sed`, your CI cache key hasher) chokes on it. Re-encode to ASCII once.

### #3 — `av==11.0.0` has no Windows wheel for Python 3.11

Either install MSVC Build Tools (multi-GB Visual Studio Installer) or bump to `av>=12` which has prebuilt wheels.

### #4 — PyQt5 ships a stale `msvcp140.dll` (v14.26 from 2020) that conflicts with cuDNN 9

**Symptom:** Python crashes with native exception `0xc0000005` (access violation) in `MSVCP140.dll` the moment you try to use the model. Event Viewer → Application Error confirms `Faulting module name: MSVCP140.dll, version: 14.26.28720.3`.

**Root cause:** Windows DLL search order: PyQt5's `Qt5\bin\msvcp140.dll` is loaded into the process when Qt is imported (its directory is added via `os.add_dll_directory()` by PyQt5 itself). cuDNN 9 was compiled against a newer MSVC runtime and calls symbols that don't exist in v14.26.

**Fix:** rename `venv\Lib\site-packages\PyQt5\Qt5\bin\msvcp140.dll` → `msvcp140.dll.bak`. The OS then falls back to `C:\Windows\System32\msvcp140.dll` (v14.40+ once you install the VC++ Redist from step 3) which is forward-compatible with what PyQt5 needs.

This crash is silent under `pythonw.exe` and silent under `Start-Process` because the process gets killed by Windows Error Reporting before any Python exception handler runs. You'll only see it in the Event Viewer.

### #5 — Closing the MainWindow with X quits the app

Look at `src/ui/main_window.py`:

```python
def closeEvent(self, event):
    self.closeApp.emit()    # → main.py exit_app() → QApplication.quit()
```

There is no minimize-to-tray-on-close behavior. The system tray icon (`QSystemTrayIcon`) is created independently and stays alive **only** if you click **Start** instead (which calls `self.hide()`).

User flow:
- **Start button** → hides window, starts hotkey listener, tray icon takes over → 👍
- **X button** → quits everything → 👎
- **Tray icon → right-click → WhisperWriter Main Menu** → restore window without restarting

### #6 — ctranslate2 doesn't auto-discover the pip-installed NVIDIA DLLs

**Symptom:** Model loads on CUDA fine (`WhisperModel(...)` succeeds, VRAM gets occupied) but the very first `model.transcribe(audio)` call raises:

```
RuntimeError: Library cublas64_12.dll is not found or cannot be loaded
```

**Root cause:** `nvidia-cublas-cu12` puts `cublas64_12.dll` in `venv\Lib\site-packages\nvidia\cublas\bin\`. faster-whisper 1.2 adds **some** NVIDIA paths to `os.add_dll_directory()` at import time (typically `cudnn`), but the cuBLAS path is hit-or-miss depending on the wheel layout it expects. ctranslate2's actual LoadLibrary call at inference time fails.

**Fix:** the `sitecustomize.py` from step 10 walks `nvidia/*/bin` and registers every subdir, both via `os.add_dll_directory()` AND by prefixing `PATH`. Belt and suspenders.

### #7 — Hotkey conflict with Claude Desktop (and others)

`ctrl+alt+space` (the upstream default and what we initially picked) is the Claude Desktop "quick chat" global hotkey on Windows. Pick something else. Good options:

- `f9` — single key, fast hold, no chord. Recommended for `hold_to_record` mode.
- `f12`, `pause` — also single keys, unused by default
- `ctrl+shift+w` / `ctrl+alt+w` — mnemonic for Whisper, low collision

Hotkey format follows pynput names (see <https://pynput.readthedocs.io/en/latest/keyboard.html>): lowercase, joined with `+`.

### #8 — Long initial download is not progress-bar'd

First launch silently downloads `large-v3` (~3 GB) from HuggingFace. It takes 1–5 minutes depending on bandwidth and looks like the app is hung. Pre-download once before deploying:

```powershell
.\venv\Scripts\python.exe -c "from faster_whisper import WhisperModel; WhisperModel('large-v3', device='cuda', compute_type='float16')"
```

### #9 — Symlink warning from HuggingFace cache

```
your machine does not support [symlinks] in C:\Users\...\.cache\huggingface\
```

Cosmetic warning. The cache works fine, just uses more disk (one copy per snapshot instead of dedup). To silence:

```powershell
[Environment]::SetEnvironmentVariable("HF_HUB_DISABLE_SYMLINKS_WARNING", "1", "User")
```

Or enable Windows Developer Mode to allow non-admin symlinks.

---

## Performance on this box

| GPU | Model | Compute | VRAM used | Latency (10s clip) |
|---|---|---|---|---|
| RTX 5070 Ti (16 GB) | large-v3 | fp16 | ~8 GB | ~1 s |

Inference is dominated by the audio length, not the compute. A 5-second utterance transcribes in well under 1 second. Switch `compute_type` to `int8` to halve VRAM use at a small quality cost; switch to a smaller model (`medium`, `small`) if you need <4 GB.

---

## Usage cheatsheet

| Action | What it does |
|---|---|
| Hold **F9**, speak, release | Records audio, transcribes, injects text at cursor |
| Tray icon → right-click → **WhisperWriter Main Menu** | Bring back the Start/Settings window |
| Tray icon → right-click → **Exit** | Clean shutdown |
| Edit `src/config.yaml`, kill+relaunch | Apply new settings (no hot reload) |
| Launch a second instance (e.g. via Desktop shortcut while it's running) | Both will fight over the hotkey — kill one |

---

## What about Ollama, PyTorch, llama.cpp?

A common question: "is there a simpler way through Ollama?"

- **WhisperWriter does not use PyTorch.** Its inference path is `faster-whisper → ctranslate2 (C++) → cuBLAS/cuDNN`. ctranslate2 is *much* leaner and faster than PyTorch for transformer inference — it's a big reason `large-v3` runs in real-time on a 16 GB GPU.
- **Ollama does not run Whisper.** Ollama is for LLMs (text-in / text-out, backed by `llama.cpp` + GGUF). Whisper is an audio encoder/decoder model that's not in scope for `llama.cpp` (there's a separate `whisper.cpp` project for that).
- If you want a Whisper alternative outside ctranslate2: **whisper.cpp** (CPU/Metal optimized, also has CUDA support but typically slower than ctranslate2 on NVIDIA) or **WhisperX** (faster-whisper + speaker diarization + word-level timestamps).
- For the local STT push-to-talk use case on an NVIDIA box, ctranslate2/faster-whisper is the right tool. No reason to switch.

---

## Repo layout

```
.
└── README.md     ← you are here
```

That's it. Everything else is in the actual install destination (`%USERPROFILE%\whisper-writer\`). This repo only exists to remember what we did, so future-you (or future-someone-else with the same hardware) can reproduce in 20 minutes instead of 4 hours.
