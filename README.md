# Cool apps for an AsteroidOS watch

The cool things we built for one smartwatch:
a Huawei Watch 2 (`sawfish`, 390×390 round screen) running
[AsteroidOS](https://asteroidos.org), an open-source Linux for watches. Most
apps are a single QML file, installed without an SDK or cross-compiler; when an
app needs something QML cannot do (unzip a file, run a system service), a small
Python helper runs as a user service on the watch.

Entries with a link have public source. The others live in a private
workspace for now.

## AI on the wrist

- **Claude voice** — hold the button, speak, release: an AI coding assistant
  on a server answers, on screen and out loud, and the conversation continues
  across presses.

- **On-watch coding agent** — an LLM agent loop that runs on the watch itself:
  the Python process, the network calls and the tool use all on the wrist.

## The watch as a remote

- **Presenter** — give your talk from your wrist. Press the watch's upper
  button and the slide moves on; the lower one goes back. No clicker to
  forget, no app on the laptop's side beyond a small script: the keys go to
  whatever has focus, so LibreOffice Impress, PDF viewers, Google Slides and
  reveal.js all follow, over Bluetooth Low Energy.
  [monperrus/asteroid-presenter](https://github.com/monperrus/asteroid-presenter)

  <img src="screenshots/presenter.svg" width="600" alt="Press the watch's upper button: the laptop gets Page Down over Bluetooth LE and the slide moves on">

- **Autolock** — the laptop locks its screen when the watch walks out of
  Bluetooth range.

## Outdoors

- **Runner** — a running app: GPS trace and heart rate, pace as the headline
  number, the run kept going when you leave the app, the screen off unless you
  press the button.
  [monperrus/asteroid-app-runner](https://github.com/monperrus/asteroid-app-runner)

  <img src="screenshots/runner.png" width="200" alt="Runner, idle: pace, distance, time and a START button">

- **GPS day** — start and stop the all-day GPS recorder (one fix every two
  minutes, the watch asleep in between, about 14 mA) and see how the day
  goes: fixes so far, the last fix, battery, drain and hours left.

  <img src="screenshots/gps-day-stopped.png" width="200" alt="GPS day, stopped"> <img src="screenshots/gps-day-recording.png" width="200" alt="GPS day, recording">

## No phone needed

- **Passes** — Wallet passes (`.pkpass`) on the wrist: a list of the passes
  that have not expired, one page of details, one page with the boarding-pass
  barcode drawn module by module so it scans at the gate. The watch itself
  unpacks the passes and encodes the Aztec and QR codes.
  [monperrus/asteroid-passes](https://github.com/monperrus/asteroid-passes)

  <img src="screenshots/passes-list.png" width="200" alt="Passes: the list of valid passes"> <img src="screenshots/passes-details.png" width="200" alt="Passes: a boarding pass's details"> <img src="screenshots/passes-code.png" width="200" alt="Passes: the Aztec code">

- **Local music** — an MP3 player for files stored on the watch, played on
  Bluetooth headphones, with no phone.
  [monperrus/asteroid-local-music](https://github.com/monperrus/asteroid-local-music)

- **Calendar sync** — a work calendar mirrored into the watch's Agenda app
  over Bluetooth Low Energy, every 15 minutes through the day, with no phone
  in between.

- **Sleep** — records sleep and wake from the watch's sensors, analysed on
  a computer afterwards (a research prototype, not a medical device).
  [monperrus/asteroid-app-sleep-analysis](https://github.com/monperrus/asteroid-app-sleep-analysis)

## Play

- **Orbit** — a two-button arcade game for the round screen: you orbit the
  centre on three rings, dodge shards and walls, pick up gems.
  **[Play it in your browser](https://monperrus.github.io/asteroid-orbit/web/)** ·
  [monperrus/asteroid-orbit](https://github.com/monperrus/asteroid-orbit)

  <img src="screenshots/orbit.png" width="200" alt="Orbit: the player dot on the middle ring, gems, shards and a red wall">

## Under the hood

The system work that makes these apps possible on this watch:

- [asteroid-ble-shell](https://github.com/monperrus/asteroid-ble-shell) — a
  shell, file transfer and app installer over Bluetooth Low Energy.
- [asteroid-bt-tether](https://github.com/monperrus/asteroid-bt-tether) — the
  watch uses the phone's internet over Bluetooth. The **Tether** app switches
  it on and off and meters it: time on, data down and up, the watch's mean
  current since START. Tethering is off after every boot.

  <img src="screenshots/tether.png" width="200" alt="Tether, connected: time on, the phone's address, data down and up, battery">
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
