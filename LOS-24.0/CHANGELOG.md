# Changelog: LineageOS 24.0 for the Galaxy Tab S2 9.7 Wi-Fi (gts210wifi)

The changes and fixes in each build, newest first. Each build is named
after its zip, `lineage-24.0-<date>-UNOFFICIAL-gts210wifi.zip`; the builds
are on the [releases page](https://github.com/rINanDO/gts210wifi-patches/releases).
How the port works and how to build it is in the [README](README.md).

### 20261231 (31 December 2026)

- Battery: apps in the background are frozen, so they no longer use the
  processor until you open them again.
- Memory: an app that is closed for lack of memory right after it was
  started in the background is not started in the background again for
  a while (up to 15 minutes). Before, push services could restart over
  and over.
- Settings: the Language & region page opens again. Before, Settings
  closed when you tried to change the language.

### 20261223 (23 December 2026)

- Wi-Fi: Wi-Fi comes back by itself after the Wi-Fi chip crashes. Before,
  it stayed off until you turned Wi-Fi off and on again.
- Wi-Fi: the tablet reconnects to your network while the screen is off.
  Before, it only looked for networks again once the screen was turned on.
- Memory: helper processes of apps such as Netflix are closed with the
  app. Before, each one stayed in memory until the next restart.
- Battery: Settings no longer starts in the background at every battery
  percent while charging.

### 20261220 (20 December 2026)

- Charging: charging while the tablet is off works again. Plug in the
  charger when the tablet is off and the battery animation appears; before,
  the tablet kept restarting, or the charging icon stood still and the
  animation never started.

### 20261215 (15 December 2026)

- Memory: the tablet no longer slows down after a few days of use. When
  the compressed swap was full, background apps were never closed, so
  the tablet kept re-reading app code from storage. Now, once less than
  10 % of swap is free, apps in the background are closed first.
- Memory: apps such as DevCheck show how much memory is really in use
  instead of 100 %. The kernel now reports the memory that apps can still
  get (`MemAvailable`).

### 20261211 (11 December 2026)

- GApps: `gts210wifi-mindthegapps-installer.zip` is new in the release.
  It installs MindTheGapps from TWRP 3.7.0, which MindTheGapps' own
  installer can't do on this tablet, and installs Google Play services as
  a normal system app, because the tablet's kernel can't load it in the
  form MindTheGapps ships it. Google's setup wizard now finishes. The
  README's Google apps section explains how to install it.
- System: no more soft reboots with Google apps installed. The system
  process ran out of address space and crashed when it built a large app
  list; the Java heap reserves half as much now.
- Network: Doze, App Standby, background restrictions and LineageOS's
  per-app network switch cut off apps' network again, and Settings shows
  data usage per app.
- Navigation: the on-screen navigation bar is off; the hardware keys do
  Back, Home and Recents.
- Audio: on a new install, ring and notifications start at a lower volume
  (step 3 of 7 instead of 5). An existing install keeps its volume.
- System: services such as the camera can no longer hang on binder
  statistics, and timeouts for broadcasts and services are extended
  correctly for apps that wait for the CPU, which avoids needless "isn't
  responding" messages.
- System: a reboot into recovery no longer hangs for 5 minutes at shutdown
  and then starts Android instead; the screen no longer turns off during
  the boot animation.
- adb: USB adb keeps working after `adb root`, `adb tcpip` and other adbd
  restarts, which used to break it until a reboot and corrupt memory.
  `adb install` works again.

### 20261210 (10 December 2026)

First release of LineageOS 24.0 (Android 17) for the tablet.

- Updates: new builds show up in Settings → System → System updates,
  which downloads them and installs them through recovery. "Recent
  changes" opens this changelog and "View downloads" the latest release.
- Updates: a ROM update keeps Google apps and other add-ons that back
  themselves up through `addon.d`, also in TWRP versions without a
  `/product` folder.
- Build: the patches build on the current LineageOS 24.0 sources, which
  dropped remote kernel builds.
