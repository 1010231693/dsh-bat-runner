# dsh-bat-runner

<p align="center"><img src="icon.svg" width="96" height="96" alt="dsh-bat-runner"></p>

<p align="center"><a href="./README.md"><b>简体中文</b></a> · <b>English</b></p>

**A plugin that runs any `.bat` script inside DSH: the terminal log shows up right on the DSH main window. Start and stop it, style the log panel, and drag or resize the panel freely.**

[<img src="assets/screenshot-running.png" width="70%" alt="Live panel: the script is running and its terminal log is printed verbatim on the DSH main window">](./assets/screenshot-running.png)

[<img src="assets/screenshot-empty.png" width="70%" alt="Empty panel: two lines of guidance when no log has arrived yet">](./assets/screenshot-empty.png)

[<img src="assets/screenshot-settings-en.png" width="70%" alt="Settings window (shown in English): Run Bat / Log file / Log appearance in three columns — the UI language is the first option under Log appearance, following DSH by default">](./assets/screenshot-settings-en.png)

## Installation

- Install from the command line (currently available):

  ```bash
  dsh plugin --profile web add dsh-bat-runner
  ```

- Or search for **dsh-bat-runner** in the DSH plugin marketplace and install it (visible once the entry is listed).

After installing, **quit DSH completely and start it again**.

## Usage

1. Move the mouse to the top-right corner of the panel and click the gear **⚙** to open the settings panel.
2. The left half lets you pick a `.bat` script from disk and start it.
3. The right half adjusts the appearance of the log panel — font, effects, and the rest.

## Compatibility & Notes

- Windows only (it relies on `cmd`, PowerShell and `taskkill`).
- Compatible with DSH 0.2.2 up to (but excluding) 0.4.0, including the 0.3.0 line; outside that range DSH skips this plugin instead of crashing the main app.
- The panel shows the script's output exactly as it is; output is decoded as GBK by default, and as UTF-8 when the script itself sets `chcp 65001`.
- The panel keeps the most recent 40 lines by default; change that in the plugin's bundle configuration (`keepLines`).

## Updates

- **0.4.7**: Compatible with DSH 0.3.0; upgrading DSH no longer keeps the main app from starting.
- **0.4.6**: Added a pin button to the log panel: click once to pin the panel in place (dragging disabled), click again to release; also fixed an occasional bug where the outer border stayed after the mouse left the panel.
- **0.4.5**: Fixed the log panel snapping back to the right edge when dragged to the far left; it can now slide past the left edge up to half its width.

---

<p align="center"><a href="./README.md"><b>简体中文</b></a> · <b>English</b></p>

## License

MIT
