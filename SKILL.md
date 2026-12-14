---
name: ellmos-sensation
version: 0.1.0
description: >
  Use when you need a permission-gated device-sensing facade (camera presence,
  microphone ambient level, short sound cues) or the presence gate that tells
  an automation (for example open-compute) to pause while the user is at the
  machine, via the `ellmos-sensation` CLI or the Python API.
---

# ellmos-sensation Skill

`ellmos-sensation` is a small, dependency-free Python package (Python >= 3.10) built around explicit, fail-closed permissions.

**Honest scope (v0.1.0):** the package defines the permission model, the data types, the gate logic and a sound-cue generator. It does **not** capture camera frames or microphone audio itself. Presence and ambient values come from `detector=` / `sampler=` callables you inject. Without them the sensors return **fixed placeholder values** (presence: user present, 1 person, confidence 0.92; ambient: 34.5 dB, no speech). Never report default output as a real measurement.

## Install (isolated)

```bash
python -m venv .venv
# activate: .venv/Scripts/activate (Windows) or source .venv/bin/activate (macOS/Linux)
python -m pip install -e ".[dev]"
```

## CLI

```bash
ellmos-sensation status                                  # permissions and sensor status as JSON
ellmos-sensation presence --allow-camera                 # presence observation (placeholder unless a detector is injected)
ellmos-sensation open-compute-gate --idle-seconds 300    # {"should_pause_open_compute": ...} as JSON
```

- `presence` raises `PermissionError` unless `--allow-camera` is given (camera defaults to `False`).
- `--idle-seconds` must be a finite, non-negative number; other values are rejected.
- All commands print JSON to stdout and exit `0`.

## Python API

```python
from ellmos_sensation import CameraPresenceSensor, SensationHub, SensationPermissions

hub = SensationHub(
    SensationPermissions(camera=True),
    camera=CameraPresenceSensor(detector=lambda: (False, 0, 0.9)),  # your real detector
)
print(hub.open_compute_gate.evaluate(hub.permissions)["should_pause_open_compute"])
```

- `SensationPermissions(camera=False, microphone=False, sound_output=True)`: strict `bool` flags; sensors raise `PermissionError` without their permission.
- `CameraPresenceSensor.check_presence(permissions)` and `MicrophoneAmbientSensor.sample_ambient(permissions)` validate injected detector/sampler output.
- `SoundSynthesizer.synthesize_cue_wav(name, permissions)` returns a short 16 kHz mono WAV (`chime`, `focus_pulse`, `alert_soft`, `listening_ready`); needs `sound_output`.
- `OpenComputePresenceGate.evaluate(permissions, idle_seconds=...)`: with camera permission it pauses while the camera check reports the user present; without it, while the last input is younger than 120 seconds.

## Boundaries

- No network access, no telemetry, no credentials needed; "zero-egress" is a property of the data types, not enforced by the operating system.
- Verify results by reading the returned JSON/dataclass fields; check `source` to tell injected detector output from placeholder values.
- Tests: `python -m pytest -q`, `ruff check .`. See [README.md](README.md) and [SECURITY.md](SECURITY.md).
