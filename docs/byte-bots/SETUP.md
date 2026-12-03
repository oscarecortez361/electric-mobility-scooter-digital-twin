# Byte Bots — Reproducible Setup & Handover (M06, December 2026)

**Team:** Oscar Cortez and Andrew Kuruvilla · ITAI 4376, Professor McManus.  
**Scope:** Classroom-scale, unoccupied ELEGOO Smart Robot Car V4.0 proof of concept. This is **not** a rider-safe powered wheelchair, certified stop mechanism, or production-ready controller. All powered motor checks require instructor approval, elevated wheels, an independent verified motor power cutoff and a clear test area.

## 1. Required hardware / software

- Raspberry Pi 5 running Raspberry Pi OS 64-bit, power supply and microSD card
- ELEGOO Smart Robot Car V4.0 / Arduino UNO with compatible motor shield and firmware
- CH340 USB data cable between Pi and Arduino; USB microphone/headset
- Python 3, `venv`, `alsa-utils`, `git`; `vosk` and `pyserial` Python packages
- Locally stored English Vosk model: `vosk-model-small-en-us-0.15`

The December 1 classroom Pi ran under user `okerscooter` with `~/bytebots-venv/bin/python`. Using unqualified `python3` failed with `ModuleNotFoundError: vosk`; this was a Python interpreter mismatch, not evidence the package was absent.

## 2. Build a new Pi environment (not independently clean-room validated)

With **motor power OFF**, install Raspberry Pi OS 64-bit; enable SSH. Establish your own authorized network access for setup (download requires Internet; normal voice inference does not).

```bash
sudo apt update
sudo apt install -y git python3-venv alsa-utils
sudo usermod -aG dialout "$USER"
# Log out and back in to activate group change.
git clone https://github.com/oscarecortez361/electric-mobility-scooter-digital-twin.git
mkdir -p ~/bytebots/models
cp electric-mobility-scooter-digital-twin/docs/byte-bots/source/voice_control_v6_final.py ~/bytebots/
python3 -m venv ~/bytebots-venv
~/bytebots-venv/bin/python -m pip install -r electric-mobility-scooter-digital-twin/docs/byte-bots/requirements.txt
```

Download the official Vosk English small model from [Vosk model downloads](https://alphacephei.com/vosk/models), then extract its directory so that `~/bytebots/models/vosk-model-small-en-us-0.15` exists. The V6 script expects **absolute paths** under `/home/okerscooter/` (including model path); either use that user or edit and test the paths for a different account. Verify without motor power:

```bash
~/bytebots-venv/bin/python -c "import vosk, serial; print('Python packages OK')"
ls -l /dev/ttyUSB*
arecord -l
```

The archived V6 script expects Arduino `/dev/ttyUSB0` at 9600 baud and microphone `plughw:2,0`; actual device numbers must be checked before use. If needed, change those script constants **only after documenting the configuration**.

## 3. Arduino firmware provenance

Inspect `docs/byte-bots/firmware/ACKFIX_2026-11-10/` and its `README_SAFETY_FIRST.md` before making hardware changes. Original source is a modification of ELEGOO Smart Robot Car V4.0 firmware 2.1.2. The archived Arduino V2/ACKFIX sketch is a **candidate source record**, not evidence that this exact revision was compiled or flashed in all floor tests. Do not assume that passing a Pi-side command validates the independent motor power cutoff or full original M3 acceptance criteria. Only an authorized hardware lead should verify/compile/flash Arduino firmware under the approved test procedure.

## 4. Offline hotspot and classroom connection

The working Pi already broadcasts **ByteBots-Offline** and uses local address `10.42.0.1`. It is **not** necessary to join the Pi to HCCpublic. Laptop should join ByteBots-Offline; "No Internet" in Windows is normal. The hotspot's Wi-Fi radio is active, but Vosk runs locally without cloud inference.

From Windows PowerShell:

```powershell
ssh okerscooter@10.42.0.1
```

Then, on the Raspberry Pi:

```bash
cd ~/bytebots
~/bytebots-venv/bin/python -c "import vosk; print('Vosk OK')"
~/bytebots-venv/bin/python voice_control_v6_final.py
```

The hotspot was already configured on the recorded Pi. **Hotspot provisioning for a different Raspberry Pi is not captured in the source archive**; it must be documented and independently tested before calling a clean-machine install fully reproducible. Never publish hotspot credentials.

## 5. Pre-arm state, commands, and failures

V6 issues an initial software STOP and requires an Arduino acknowledgement, then displays: `Wheels elevated, physical cutoff ready, approval confirmed? Type ARM:`. **Do not type ARM unless each listed condition is actually satisfied.** The current implementation uses one **225 ms** pulse at speed 40 for each direction command. Its old startup banner incorrectly prints "350 ms".

Valid speech phrases:
- `Byte Bots forward`
- `Byte Bots backward`
- `Byte Bots left`
- `Byte Bots right`
- `Stop` — issues STOP, disarms and ends the V6 listening session; re-start and re-arm for another session

A Ctrl-C also runs the program's STOP/disarm cleanup but is **not an independent physical emergency stop**. Unknown speech should not trigger movement, but that alone is not a validated hazardous-motion prevention system.

| Observation | Safe response |
|---|---|
| `ModuleNotFoundError: vosk` | Use `~/bytebots-venv/bin/python` rather than system Python |
| `Initial STOP not acknowledged` | Abort; inspect Arduino USB power/serial and installed firmware with motor power isolated |
| `Arduino ARM not acknowledged` | Abort; serial controller/firmware do not match the expected protocol |
| `No confirmed motor ACK` | Abort; check version/ACK protocol; do not force movement |
| `Microphone disconnected` | Abort; check `arecord -l`, headset power and device mapping |
| Any unexpected wheel motion | Use independent physical cutoff immediately, stop testing and document fault |

After tests and with motor power isolated, `sudo shutdown -h now`; wait for the Pi to halt before disconnecting Pi power. Never treat unplugging live motor wiring as an emergency STOP procedure.

## 6. Traceability and evidence

See the course's M3 blueprint (C1–C6/S1–S14), the M5 recorded tests, [project README](README.md), recovered code under [source](source/) and [firmware](firmware/), and the Milestone 6 report/appendix for **PASS / PARTIAL / NOT VERIFIED** evidence distinctions. Source code, archived tests and the Nov home video clips establish meaningful functionality; they do not independently establish all numerical acceptance targets. Retain dated test logs and the precise Pi+Arduino versions used for each run.

## 7. Ownership and next steps

Oscar — project management, hardware integration/testing, safety documentation and handover. Andrew — speech/model research and chair/CAD integration contributions documented by the team. Human-use engineering would require independent stop certification, calibrated obstacle sensing, broader speech studies, privacy controls, operator training and a supported production lifecycle.
