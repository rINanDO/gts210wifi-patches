# Changelog: LineageOS 24.0 for the Galaxy Tab S2 9.7 Wi-Fi (gts210wifi)

The changes and fixes in each build, newest first. Each build is named
after its zip, `lineage-24.0-<date>-UNOFFICIAL-gts210wifi.zip`; the builds
are on the [releases page](https://github.com/rINanDO/gts210wifi-patches/releases).
How the port works and how to build it is in the [README](README.md).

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
