# Installation

## From PyPI (recommended)

```bash
pip install murineshiftwork
```

## Optional extras

| Extra | Installs | Use |
|---|---|---|
| `.[tasks]` | `msw-tasks-core` | Bundled calibration and hardware test tasks |
| `.[qt]` | PyQt6, pyqtgraph | Online plotting panel |
| `.[rce]` | `msw-rce` (with `rpi-camera-ensemble[conductor]`) | RPi camera ensemble camera backend |
| `.[oe]` | `msw-open-ephys` | Remote Open Ephys control (start/stop recording) |
| `.[pulsepal]` | `pypulsepal` | PulsePal optogenetic stimulator |
| `.[calibration]` | `serial-scale-hx711`, `serial-scale-bench` | Valve calibration with serial scales |
| `.[keyboard]` | `sshkeyboard` | Remote keyboard input |
| `.[full]` | all of the above | Full acquisition stack |

```bash
pip install "murineshiftwork[tasks,rce,oe]"   # tasks + cameras + ephys
pip install "murineshiftwork[full]"            # everything
```

## System dependencies

On Linux, sound output needs the native PortAudio library, which `pip` does not
install: `sudo apt install libportaudio2` on every rig (the macOS and Windows
wheels bundle it). Without it sessions run silently without sound; see
[Sound Output](../setup/sound.md).

## Development install (from source)

```bash
git clone https://github.com/MurineShiftWork/murineshiftwork
cd murineshiftwork
pip install -e ".[dev]"
```

## Verify

```bash
msw --version
msw setup list
```
