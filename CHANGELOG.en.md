# Changelog

Changes this fork adds on top of upstream Skyward 0.5.1. The `-1`, `-2` in a
version are this fork's own revision numbers.

## 0.5.1-7 — 2026-12-07

- The stock build is now `PKR110_15.0.0.861(CN01)` everywhere: artifact name,
  both READMEs, `stock/hummer/README.md` and the home screenshot.
- Fixed CI's **Lint and test**: after `Battery` gained its `soh` field, the
  `Battery { ... }` literals in tests now set it, and the Chinese assertion
  says `健康度 93%`.
- Version bumped to `0.5.1-7`, with `Cargo.lock` updated.

## 0.5.1-6 — 2026-12-07

- Two taps on the **status bar** now put a lit panel to sleep.
- Pattern drawing now repaints only the grid rectangle instead of composing
  the whole page.
- Added an adbd fallback service: eight seconds after boot, if
  `init.svc.adbd` is not running, it sets `sys.usb.config=adb` and starts
  adbd again.

## 0.5.1-5 — 2026-12-07

- Settings → General has two separate switches:
  - **Double-tap to wake**, off by default; its note says the panel stays on
    under a black frame, which costs power;
  - **Double-tap to sleep**, on by default.
- Both are stored in `/metadata/skyward/settings.json` and kept across starts.
- Battery health reads OPPO's `battery_soh` instead of deriving it from
  `charge_full / design` and showing 100%.

## 0.5.1-4 — 2026-12-07

- Fixed double-tap wake: screen-off no longer calls
  `surface.rest()/turn_off()` and stops the touch controller; the panel stays
  on under a black frame with the backlight at 0.
- Added roughly 60 fps frame pacing so touch events do not queue whole-screen
  repaints.

## 0.5.1-3 — 2026-12-07

- Added double-tap to wake and to sleep.
- Battery health started reading `battery_soh`.

## 0.5.1-2 — 2026-12-07

- Battery health shows the real SOH.
- The flash script starts on Enter and reboots with
  `fastboot reboot recovery`.
- ADB calls the toolbox's original adb path and does not restart the server
  when a device is already visible.

## 0.5.1-1 — 2026-12-07

- The whole OPPO `phoenix_recovery` service is commented out, so it can no
  longer restart the phone after four minutes.
- The version drops `ossi` and becomes `0.5.1-1`.
- The flash script reboots to recovery and leaves its window open.

## 0.5.1-ossi.1 — 2026-12-06

- First custom build: Skyward packed on the 861 stock recovery, with
  decryption, WLAN, MTP and gestures working.
