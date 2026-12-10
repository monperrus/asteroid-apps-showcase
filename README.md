# Apps for a Huawei Watch 2 running AsteroidOS

A growing collection of apps, watchfaces and system work for one smartwatch:
a Huawei Watch 2 (`sawfish`, 390×390 round screen) running
[AsteroidOS](https://asteroidos.org), an open-source Linux for watches. Most
apps are a single QML file, installed without an SDK or cross-compiler; when an
app needs something QML cannot do (unzip a file, run a system service), a small
Python helper runs as a user service on the watch.

Entries with a link have public source. The others live in a private
workspace for now.

## Apps on the watch

### Sport and outdoors

- **Runner** — a running app: GPS trace and heart rate, pace as the headline
  number, the run kept going when you leave the app, the screen off unless you
  press the button.
  [monperrus/asteroid-app-runner](https://github.com/monperrus/asteroid-app-runner)

  <img src="screenshots/runner.png" width="200" alt="Runner, idle: pace, distance, time and a START button">

- **GPS day** — start and stop the all-day GPS recorder (one fix every two
  minutes, the watch asleep in between, about 14 mA) and see how the day
  goes: fixes so far, the last fix, battery, drain and hours left.

  <img src="screenshots/gps-day-stopped.png" width="200" alt="GPS day, stopped"> <img src="screenshots/gps-day-recording.png" width="200" alt="GPS day, recording">

- **Tabata** — an interval timer for Tabata workouts.

- **GPS test** — fixes, satellites and time to first fix, straight from the
  watch's u-blox receiver through the vendor GPS driver (no Android runtime).

### Travel and everyday

- **Passes** — Wallet passes (`.pkpass`) on the wrist: a list of the passes
  that have not expired, one page of details, one page with the boarding-pass
  barcode drawn module by module so it scans at the gate. The watch itself
  unpacks the passes and encodes the Aztec and QR codes.

- **Images** — pictures from the watch's storage on a white screen, scaled by
  whole pixels, for codes and tickets.

- **Local music** — an MP3 player for files stored on the watch, played on
  Bluetooth headphones, with no phone.
  [monperrus/asteroid-local-music](https://github.com/monperrus/asteroid-local-music)

- **Calendar sync** — a work calendar mirrored into the watch's Agenda app
  over Bluetooth Low Energy, every 15 minutes through the day, with no phone
  in between.

- **Sleep** — records sleep and wake from the watch's sensors, analysed on
  a computer afterwards (a research prototype, not a medical device).
  [monperrus/asteroid-app-sleep-analysis](https://github.com/monperrus/asteroid-app-sleep-analysis)

### Talk to it, play with it

- **Claude voice** — hold the button, speak, release: an AI coding assistant
  on a server answers, on screen and out loud, and the conversation continues
  across presses.

- **On-watch coding agent** — an LLM agent loop that runs on the watch itself:
  the Python process, the network calls and the tool use all on the wrist.

- **Orbit** — a two-button arcade game for the round screen: you orbit the
  centre on three rings, dodge shards and walls, pick up gems.

- **PySide Home** — a home screen written in Python with Qt (PySide), to show
  that Python GUI toolkits run on the watch.

### Watch and laptop

- **Presenter** — the watch as a slide clicker: its buttons move the laptop's
  slides over Bluetooth Low Energy.
  [monperrus/asteroid-presenter](https://github.com/monperrus/asteroid-presenter)

- **Autolock** — the laptop locks its screen when the watch walks out of
  Bluetooth range.

### Housekeeping

- **Uninstall** — remove apps you installed: tap an app, confirm. Nothing is
  deleted, the app goes to a trash folder and can be put back.

## Watchfaces

- **Battery face** — time and battery, then the drain over the last hour, how
  often the watch woke, the alarms armed and today's GPS fixes: the watch's
  power state at a glance.
- **GPS face** — time and the live position (or satellites in view while it
  searches).

## Under the hood

The system work that makes these apps possible on this watch:

- [asteroid-ble-shell](https://github.com/monperrus/asteroid-ble-shell) — a
  shell, file transfer and app installer over Bluetooth Low Energy.
- [asteroid-bt-tether](https://github.com/monperrus/asteroid-bt-tether) — the
  watch uses the phone's internet over Bluetooth.
- [asteroid-sawfish-gps](https://github.com/monperrus/asteroid-sawfish-gps) and
  [sawfish-shd](https://github.com/monperrus/sawfish-shd) — GPS behind the
  sensor hub: the protocol, all-day tracking, time to first fix.
- [asteroid-sawfish-audio](https://github.com/monperrus/asteroid-sawfish-audio)
  — a working speaker and microphone.
- [asteroid-sawfish-lte](https://github.com/monperrus/asteroid-sawfish-lte) —
  LTE on the watch.
- [asteroid-pip](https://github.com/monperrus/asteroid-pip) — pip packages,
  compiled extensions included, installed on the watch over adb.

Built with AI assistance (Claude Code).

Text and screenshots: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
