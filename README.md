# Project Picasso

Picasso is a local web app for an Arduino wall drawing machine. You type (or say) something like "Draw a butterfly". The app shows the drawing and simulates it, then the machine draws it over USB.

Everything runs on your own computer. No account is needed. An internet connection is only needed for the first setup and for the optional AI drawings.

![Drawing studio](docs/screenshots/phase-6-studio.png)

## Software you need

| Software | Version | What it's for |
| --- | --- | --- |
| [Python](https://www.python.org/downloads/) | 3.12 or newer | Backend, setup and launcher scripts |
| [Node.js](https://nodejs.org/) (comes with npm) | 22.12 or newer | Building the web interface |
| [Git](https://git-scm.com/) | any | Getting the code |
| [VS Code](https://code.visualstudio.com/) | any | IDE we use (install the **Python** extension) |
| [Arduino IDE 2](https://www.arduino.cc/en/software) | 2.x | Uploading the firmware to the Arduino (only needed once per machine) |
| Chrome, Edge or Firefox | recent | Using the app |

Optional:

- `g++`, for the firmware host tests.
- An OpenAI API key, for AI drawings (see below).
- The CH340 USB driver on Windows/macOS, if the Arduino doesn't show up as a port. Linux already has it.

We built and tested it on Linux. macOS and Windows should work but haven't been tested. On Windows, type `python` instead of `python3` in the commands below.

## Open the project

```bash
git clone https://github.com/RajdeepSah/Project-Picasso.git
cd Project-Picasso
code .
```

Or in VS Code: **File → Open Folder** and pick the `Project-Picasso` folder. Open a terminal there (**Terminal → New Terminal**) for the commands below.

## Set up (first time only)

```bash
python3 scripts/setup.py
```

This creates a `.venv/` folder, installs the Python and npm packages, downloads the offline speech model (about 480 MB) and builds the interface. It takes a few minutes.

- Add `--no-voice` to skip the speech model.
- On Ubuntu/Debian, if you get a `venv` or `ensurepip` error, install it first: `sudo apt install python3-venv`.

## Run it

```bash
python3 scripts/picasso.py
```

The browser opens **http://127.0.0.1:8000** by itself. Keep the terminal open while you use the app, and press **Ctrl+C** to stop it.

Other options:

```bash
python3 scripts/picasso.py --port 8001      # use another port
python3 scripts/picasso.py --no-browser     # don't open the browser
python3 scripts/picasso.py --dev            # live reload while editing code (opens port 5173)
python3 scripts/setup.py --skip-install     # rebuild after code changes
```

## Using the app

Type a command and press **Enter**. Some to try:

- `Draw a beautiful mandala`
- `Draw a butterfly 120 mm wide`
- `Draw a circle diameter 100`
- `Draw a spiral with 5 turns`

Circles, rectangles, spirals, butterflies, mandalas and geometric patterns are drawn offline for free. You can also import an image (PNG, JPG, ...) or a G-code file. Every drawing is saved in **History**, and you can download it as `.gcode`, `.svg` or `.png`.

**Voice:** click the microphone, say the command, then check the text and press Enter. Speech is recognised on your computer.

**AI drawings (optional):** for anything the offline shapes can't do ("a cat on a skateboard"), copy `.env.example` to `.env`, put your key in `OPENAI_API_KEY=`, and restart the app. Each AI request is billed to your OpenAI key.

## Drawing on the real machine

Do these once per machine:

1. On Linux, give yourself access to the USB port: `sudo usermod -aG dialout $USER`, then log out and back in.
2. In the app, open **Machine → Record / edit measurements**, enter your machine's measurements and save.
3. Generate the firmware config with `python3 scripts/firmware.py config --profile <profile-id>`.
4. In Arduino IDE, install the libraries from `Drawbot_C/02 arduino code/Library` (SD, Servo, TinyStepper_28BYJ_48, U8g2). Then open `firmware/WallDrawingMachine/WallDrawingMachine.ino` and upload it with the motor power off.
5. Enter the configuration ID shown on the machine's *Info* screen into the profile, then mark the profile verified.

Then for each drawing:

1. Press **Execute** next to *Simulation* and connect to the Arduino's port (usually `/dev/ttyUSB0` on Linux, `COMx` on Windows).
2. Connecting resets the Arduino. Put the pen at the origin, then on the keypad choose **Setup → Set origin**.
3. Tick *The drawing area is clear* and press **Start drawing**. **Stop** in the app or **ESC** on the keypad stops it at any time.

More detail is in the [firmware README](firmware/README.md) and the [commissioning guide](docs/FIRMWARE_COMMISSIONING.md).

## Folders

| Folder | What's in it |
| --- | --- |
| `backend/` | Python FastAPI server: drawing generators, G-code, storage, USB |
| `frontend/` | React + TypeScript interface (Vite) |
| `firmware/` | Arduino sketch that runs on the machine |
| `scripts/` | Setup, launcher and firmware helper scripts |
| `tests/` | Python tests |
| `docs/` | Architecture, protocol, phase reports and guides |
| `data/` | Your saved drawings (created when you first run the app, not in git) |
| `Drawbot_C/`, `SdCard/` | Original files from the machine kit, kept unchanged |

## Running the tests

```bash
.venv/bin/python -m pytest -q          # backend + firmware host tests

cd frontend
npm run typecheck
npm test
```

On Windows the Python path is `.venv\Scripts\python`.

## Common problems

- **Port 8000 is already in use.** Run with `--port 8001`, or close the other copy of the app.
- **Permission denied on `/dev/ttyUSB0`.** You're not in the `dialout` group yet (step 1 above). Also close the Arduino IDE Serial Monitor, because only one program can use the port at a time.
- **"Serial connection closed" in the middle of a drawing.** This is usually the USB connection dropping, not a bug in the app. Run `journalctl -k | tail` and look for a USB disconnect. The usual cause is the motors and servo drawing too much power from the Arduino's USB 5 V, so power them from a separate supply. A short, good USB cable also helps.
- **The microphone button says voice isn't installed.** Run `.venv/bin/python -m backend.app.voice download`.
- **The page looks out of date after pulling new code.** Run `python3 scripts/setup.py --skip-install`, or run `python3 scripts/setup.py` again if new packages were added.

## More docs

- [Architecture](docs/ARCHITECTURE.md)
- [Offline drawing commands](docs/OFFLINE_DRAWING_COMMANDS.md)
- [G-code format](docs/GCODE_CONTRACT.md)
- [USB serial protocol](docs/SERIAL_PROTOCOL.md)
- [Development plan](docs/DEVELOPMENT_PLAN.md) and phase reports (`docs/PHASE_*_REPORT.md`)
- API reference: run the app and open **http://127.0.0.1:8000/docs**
