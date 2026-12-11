## CMDLite 2613 AX — Crystal Liquid Glass (`2613-Lite-AX-LG`)

- **One-Shot / Manual Mode:** `loop.sh`, `promotion.sh start`, and `charge/speed.sh` no longer run automatically in the background; `promotion.sh` now executes `apply-adaptive` in a single one-shot pass.
- **New WebUI Action:** Added a **Run All (One-Shot)** button on the **Home** tab to manually trigger `service.sh` (ideal for temproot & AxManager environments).
- **`promotion.sh` Overhaul:** Rewritten in pure POSIX `sh` to eliminate syntax errors in AxManager BusyBox Standalone Mode, plus added support for `com.mobilelegends.mi`.
- **Temproot & AxManager Stability:**
  - Replaced the `/system/bin` alias loop with `export PATH`.
  - Added a PID lock in `service.sh` and explicit `sh` invocations across all sub-scripts and WebUI calls.
  - Applied `su 2000 -c` fallback only when needed to prevent hangs and duplicate notifications.
  - Removed the blocking `sleep 30m` call in `thermal.sh`.
- **Performance & System Hygiene:** Removed `chmod 444` sysfs locks and stutter-inducing `debug.sf.*` props; configured `sugov_ext` governor, `read_ahead_kb=256`, clean system dump, and dropped `webui.apk`.
