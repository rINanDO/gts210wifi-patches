# LineageOS 24.0/Android 17 patches for Galaxy Tab S2 9.7 Wi-Fi (gts210wifi)

These instructions assume that:

- the LineageOS 24.0 sources live (or will live) in `~/android/system`
  (see <https://github.com/LineageOS/android/tree/lineage-24.0>)
- this repository is cloned in `~/android/system/patches/gts210wifi-patches`
- `git`, `git-lfs`, `repo` and `xmllint` are installed, plus the usual
  LineageOS build dependencies

All scripts accept the source root as their last argument and default to the
current directory. Run them directly (`./setup.sh`); sourcing them
(`. setup.sh`) also works.

## Quick start: set up everything

```bash
cd ~/android/system
patches/gts210wifi-patches/LOS-24.0/setup.sh
```

`setup.sh` does the whole job and can be re-run at any time:

1. `repo init -b lineage-24.0 --git-lfs` if the directory isn't a checkout yet
2. `cleanup.sh`: removes local manifests of other devices and drops any
   previously applied patches (gts210wifi's or another device's)
3. installs `exynos5433-24.0.xml` into `.repo/local_manifests/`
4. `repo sync -d --force-sync`
5. `apply.sh`

Options: `-y` (don't ask for confirmation), `--force` (see
[Cleaning up](#cleaning-up)), `-j N` (parallel sync jobs).

## Build the ROM

```bash
cd ~/android/system
. build/envsetup.sh
brunch gts210wifi
```

Your build will be put (after many hours) in:

`~/android/system/out/target/product/gts210wifi`

## Google apps (MindTheGapps)

`MindTheGapps-17.0.0-arm-*.zip` (the 32-bit arm package) can't be flashed
as is. Its installer fails on this tablet in several places:

- It first tests the zip with `unzip -t`, which the BusyBox unzip of TWRP
  3.7.0 doesn't have, and then reports "Package is corrupted! Aborting"
  although the zip is fine.
- It looks for the system partition as `/dev/block/bootdevice/by-name/system`
  or in a `recovery.fstab` with the device in the first column; the
  tablet's is `SYSTEM`, and TWRP's fstab lists the mount point first
  ("Could not mount /mnt/system"). It also reads `ro.bionic.arch`, which
  TWRP doesn't set.
- Google Play services (`com.google.android.gms`) comes as an APEX module,
  `com.google.android.gmssystem`, whose payload is an EROFS image. The
  3.10 kernel has no EROFS (it arrived in 4.19), so apexd can't mount it.
  Play services is then missing, the Play Store doesn't start, and Google's
  setup wizard can't finish.

`gts210wifi-mindthegapps-installer.zip` works around this; every release
from 20261211 on has it attached. Copy it next to
a MindTheGapps zip on the tablet, for example in `/sdcard/ROMS`, and flash
the installer zip in TWRP after the ROM, not the MindTheGapps zip. It takes
the newest `MindTheGapps-*-arm-*.zip` in its own folder and:

1. unpacks it on `/data` instead of `/tmp`;
2. unpacks the Play services APEX with a static `fsck.erofs` (in the zip)
   and installs Play services as a plain privileged system app in
   `/system/product/priv-app/PrebuiltGmsCoreVic`, with the APEX's
   permission files in `/system/product/etc`;
3. runs MindTheGapps' own installer with six lines changed: no `unzip -t`,
   the folder unpacked above instead of `/tmp`, `SYSTEM` as the system
   partition, `arm` when `ro.bionic.arch` is empty, and cleaning up its
   work folder. When a later MindTheGapps changes those lines, the zip
   stops with "Unsupported MindTheGapps version" before it changes
   anything.

MindTheGapps' installer checks the free space on system itself and leaves
out its large optional apps if they don't fit. The MindTheGapps zip itself
isn't changed, so the installer zip works with later MindTheGapps releases
as long as their installer keeps those lines. MindTheGapps' addon.d script
keeps the Google apps across ROM updates; if they are gone after one, flash
the installer zip again.

To build the zip (`fsck.erofs.static` comes from `external_erofs-utils`
0001; it isn't installable, so it is built by its output path):

```
m out/soong/.intermediates/external/erofs-utils/fsck.erofs.static/android_arm_armv8-a_cortex-a53/fsck.erofs.static
device/samsung/gts210wifi/mindthegapps/make-mindthegapps-zip.sh <output-dir>
```

## Publishing a build as an OTA update

The Updater app in Settings → System → System updates reads its list of
builds from `ota/gts210wifi.json` in this repository (the
`updater_server_url` string in the Updater overlay of
`device/samsung/gts210wifi`; the `lineage.updater.uri` property can't hold
the URL, as property values are limited to 91 bytes). It offers a build
when its `type` matches the installed one (`UNOFFICIAL`) and its
`datetime` is newer than the installed build's `ro.build.date.utc`. It
downloads the zip and reboots into recovery, which installs it.

To publish a build, add its entry to [CHANGELOG.md](CHANGELOG.md) first,
then:

```bash
patches/gts210wifi-patches/LOS-24.0/ota/publish-ota.py \
    out/target/product/gts210wifi/lineage-24.0-<date>-UNOFFICIAL-gts210wifi.zip
```

The script creates the GitHub release `lineage-24.0-<date>` and uploads
the zip, together with the MindTheGapps installer zip, which it builds with
`make-mindthegapps-zip.sh` (`fsck.erofs.static` has to be built, see
above). The release notes list the changelog entries of all builds since
the previous release, grouped by topic (the word before the colon that
starts each entry, like `Audio`), followed by an install note and the
zip's sha256. A file `ota/notes/<date>.md` replaces the list for that
release; the first release uses one to summarize the whole port. The
script then adds the build to `ota/gts210wifi.json` and commits and
pushes that file. A second build of the same day replaces the zip in its
release. It refuses a zip whose build date doesn't match its name: the
older zip names in `out/` are hard links to the newest build. `--dry-run`
shows what it would do. It takes the GitHub token from git's credential
store.

Notes:

- Builds without this URL ask LineageOS's own server, which doesn't know
  this tablet. The first build with it has to be installed by hand in
  TWRP.
- "Recent changes" in the Updater opens [CHANGELOG.md](CHANGELOG.md) and
  "View downloads" the latest release (an overlay in
  `device/samsung/gts210wifi`).
- `android_bootable_recovery` 0003 makes uncrypt also write the recovery
  arguments to `/cache/recovery/command`, so a TWRP that doesn't read the
  misc partition still installs the downloaded update.
- `android_vendor_lineage` 0003 lets a ROM update keep Google apps and
  other `addon.d` add-ons when TWRP has no `/product` folder (recoveries
  older than Android 10). The backup script looked for the LineageOS
  version there and skipped the backup.

## Cleaning up

To return the tree to plain LineageOS 24.0, without any local manifest or
patches:

```bash
cd ~/android/system
patches/gts210wifi-patches/LOS-24.0/cleanup.sh
```

This works on the whole tree, whichever device it was set up for. It lists
what it is going to do and asks before doing it:

- local manifests are moved to `.repo/local_manifests.backup/<date>/`
- unfinished `git am`/rebase/cherry-pick operations are aborted
- local commits (applied patches) are dropped and every project is synced to
  its manifest revision; add `--fetch` to also fetch updates from the network

It refuses to continue when a project has uncommitted changes, or when a
device repo has commits that aren't pushed to any remote. Commit/push or stash
that work first, or pass `--force` to throw it away.

## Applying or reverting only the patches

When the local manifest is already installed and synced:

```bash
cd ~/android/system
patches/gts210wifi-patches/LOS-24.0/apply.sh
patches/gts210wifi-patches/LOS-24.0/revert.sh
```

A repo whose patches don't apply is left in the middle of `git am` so it can
be resolved by hand; the output points at a log with the details. `revert.sh`
aborts that and resets the patched repos with `repo sync`.

## Maintaining the patch set

- The patched repositories are listed once, in `common.sh` (`PATCHED_REPOS`).
  To track a new repo, add a line there and put its `git format-patch` output
  in the matching `android_*` directory.
- Device, kernel, hardware and vendor repos, including `hardware/samsung`,
  are forks listed in `exynos5433-24.0.xml`.
  `create-lineage-24.0-branches.sh` creates and pushes the `lineage-24.0`
  branch in each of them.

## What the patches address

The Tab S2 (exynos5433) is a legacy device: a Linux 3.10 kernel, no Treble,
no separate vendor partition, and closed-source blobs built for Android 6-7.
LineageOS 24.0 builds against current AOSP, which has removed much of the
compatibility code these blobs and this kernel depend on. The patches put
it back, grouped here by problem rather than by repository.

- **No BPF in the kernel** (`system_bpf`, `system_netd`,
  `packages_modules_Connectivity`, `packages_modules_DnsResolver`,
  `frameworks_native`): Android now requires eBPF for network statistics,
  per-app firewalling and DNS. The BPF loaders, netd and DnsResolver no
  longer abort when BPF is missing. Beyond the usual no-BPF patches, this
  release needed more:
  - NetBpfLoad has two new kernel-version gates (5.10 and 5.15) that stopped
    it before it set `bpf.progs_loaded`.
  - `BpfNetMaps` crashed system_server when the BPF maps were missing: once
    at boot (uid permission maps) and once as soon as Wi-Fi got an IP
    address (local-network access map). Both are now guarded.
  - `LocalNetEventHandler` and `LoopbackEventHandler` aborted system_server
    when their BPF ring buffers weren't there.

  `gpuservice` is disabled, because its GPU memory accounting needs BPF.
- **Background network restrictions and traffic stats without BPF**
  (`system_netd` 0004, `packages_modules_Connectivity` 0014,
  `packages_modules_DnsResolver` 0002, and the `gts2-common` device tree):
  Doze, App Standby, Android 16's background restriction and LineageOS's
  per-app network switch are BPF firewall chains, which did nothing on
  this kernel, so apps kept their network with the screen off and in the
  background. netd builds them as iptables chains again, as on Android 12
  (`fw_dozable`, `fw_standby`, `fw_background`, `fw_restricted`, ...,
  each with an `_in` chain for incoming packets). Without BPF,
  Connectivity keeps its configuration, UID owner and data saver maps in
  memory, so blocked reasons, the blocked status apps are told and closing
  the sockets of a blocked app (the kernel's `SOCK_DESTROY`) work as with
  BPF, and it sends every firewall change on to netd. The owner match
  comes from the kernel's `xt_qtaguid`; as with BPF, incoming packets are
  only dropped when they belong to a socket of a blocked app. The DNS
  resolver refuses the lookups of a blocked app at once, through a new
  `is_uid_blocked` callback into netd's firewall. Traffic is counted per
  app and per interface by `xt_qtaguid` again, as up to Android 9, so
  Settings shows data usage: netd adds the `-m owner --socket-exists`
  tracking rules (the BPF accounting rules used `xt_bpf` and failed to
  load), and Connectivity reads `/proc/net/xt_qtaguid/stats` and
  `iface_stat_fmt`, also for `TrafficStats`, with foreground traffic in
  its own counter set. `init.universal5433.rc` gives the qtaguid files the
  groups qtaguid checks (`net_bw_stats`, `net_bw_acct`), and system_server
  may write the `ctrl` file.
- **Kernel without netlink TCP info** (`packages_modules_NetworkStack`):
  reverts the NetworkStack changes that require querying TCP info over a
  netlink socket and parsing kernel netlink events, and fixes the code those
  reverts restored so it builds against current NetworkStack.
- **cgroup v1-only kernel** (`system_core`, `frameworks_base`,
  `system_netd`, `system_zygote`): the kernel has no cgroup v2. These revert
  the v2-only freezer and memcg defaults, let cgroup setup continue when a
  controller fails to mount, and make process-group creation failures
  non-fatal in the framework and netd. `system_zygote` does the same for
  Android 17's Rust `zygote_next`, which starts the native-only sandboxed
  processes of Chrome and WebView. It aborted every child with "Unable to
  create cgroup for process". It now also skips capabilities newer than the
  kernel (3.10 stops at `CAP_BLOCK_SUSPEND`) when dropping the bounding set,
  and logs Rust panics to logcat, because `zygote_next`'s stderr goes to
  /dev/null. These patches are the same as galaxys7-patches'
  `system_zygote`.
- **Wi-Fi driver hangs** (`packages_modules_Wifi` 0001): bcmdhd reports a
  firmware crash, a command timeout or a lost PCIe link as a disconnect
  with a reason code of 0x8000 or above. The Samsung Wi-Fi HAL is too old
  to turn that into a subsystem restart, so Wi-Fi stayed down until it was
  toggled by hand. The framework now restarts Wi-Fi itself on such a
  reason, at most twice an hour. The kernel passes the reason on since a
  Makefile typo (`DHDCFALGS`) is fixed, and builds the driver's scheduled
  scan (`WL_SCHED_SCAN`), which Android needs for PNO, the scan that finds
  saved networks while the screen is off. `gts2-common` sets the Wi-Fi
  options in an overlay for the Wi-Fi module (`WifiOverlay`), because the
  old overlays of `frameworks/base` no longer reach it.
- **Leftover app zygotes** (`system_core` 0008): without cgroup v2,
  `killProcessGroup()` only signals the process group. App zygotes, the
  helper processes that apps such as Netflix use, stay in the zygote's
  group, so each one was left behind until the next reboot when its app
  closed. They are now signalled directly.
- **Settings started at every battery percent** (`frameworks_base` 0022):
  the battery level broadcast started the Settings process each time,
  which ignores it unless the battery is charged.
- **App freezer** (`frameworks_base` 0023, `system_core` 0009, plus
  `kernel/samsung/universal5433` and `device/samsung/gts2-common`): Android
  freezes cached apps so they use no CPU in the background, but only with
  the cgroup v2 freezer, so it was off ("Freezer disabled"). The kernel has
  the cgroup v1 freezer: `cgroups.json` no longer maps the freezer to
  cgroup v2, and the framework freezes each app in its own
  `/dev/freezer/pid_<N>` group. The kernel got three fixes for this:
  system_server may move other apps' processes into a freezer group, a
  frozen app dies at once when it is killed (otherwise the low-memory
  killer can't free its memory), and binder can freeze a process
  (`BINDER_FREEZE` and `BINDER_GET_FROZEN_INFO`, backported from Linux
  5.11-5.13; without them ActivityManager turns the freezer off).
- **Background start backoff** (`frameworks_base` 0024, 0025): when the
  low-memory killer kills an app right after a background start, further
  background starts are held off for 1, 2, 4, 8 and at most 15 minutes, so
  a push service can't restart in a loop. During the wait the app gets no
  background jobs and binds that would start it again are refused;
  opening the app ends the wait. AOSP would only allow it on low-RAM
  devices, so gts2-common turns it on with `ro.config.bg_start_backoff`.
  The state is in `dumpsys activity settings`.
- **Old kernel syscalls** (`bionic`, `art`, `external_perfetto`,
  `frameworks_native`, `frameworks_base`, `system_vold`, `system_core`): `memfd_create` version checks, `MADV_WIPEONFORK` in
  `arc4random`, `renameat2` (`renameat()` is reverted to the old
  implementation) and `epoll_pwait2` (Linux 5.11; without a fallback
  `BLASTBufferQueue` can't release buffers). `Bitmap` keeps using ashmem
  instead of memfd, because memfd broke apps such as YouTube with "Could not
  copy bitmap to parcel blob". `libbinder` no longer aborts when it shrinks
  its thread pool. `FileUtils` copies in userspace when splicing from a
  socket fails: kernels before 4.2 can't splice from a unix socket, so every
  streamed `adb install` failed with "splice failed: EINVAL". After a
  framework restart, vold also detaches the dead FUSE mount that kernels
  before 4.x leave on `/storage/<volume>`; otherwise `/sdcard` gave
  "Transport endpoint is not connected" to adb shell and native daemons.
  init skips the zram `swapoff` at shutdown when the kernel has no zram
  backing device support: on legacy kernels it can hang until the reboot
  monitor forces the reboot after 5 minutes and drops the reboot target, so
  `adb reboot recovery` booted Android.
- **Old prebuilt blobs** (`bionic`): linker shim libraries
  (`LD_SHIM_LIBS`), ignoring library namespaces so vendor blobs can load
  system libraries, a per-process target SDK override, and the pre-Android 9
  mutex behaviour these blobs expect.
- **No Treble, no vendor partition** (`system_linkerconfig`, `build_soong`,
  `build_make`, `frameworks_native`):
  - restores the non-Treble linker configuration;
  - fixes Soong's filesystem generator for vendor-only modules installed
    under `/system/vendor`;
  - fixes the OTA build writing `recovery-from-boot.p` to a path nothing
    reads, which made `otapackage` fail with `AssertionError`.
  - keeps `libbinder`'s binder stats observer out of vendor executables:
    without a vendor partition they load the system `libbinder`, and when
    the observer picked vndservicemanager it waited forever, which could
    hang every `/dev/vndbinder` client, such as the camera provider.
- **Samsung boot image and kernel build** (`build_make`, `build_soong`,
  `system_tools_mkbootimg`, `prebuilts_build-tools`, `vendor_lineage`):
  - `dt.img` support in boot and recovery images (`mkbootimg --dt`);
  - device-specific header overrides (`TARGET_SPECIFIC_HEADER_PATH`), and
    automatic use of the kernel header library;
  - xz 5.2.5 for the kernel build;
  - uncompressed APEXes;
  - LineageOS's kernel flags no longer replace the device's own GCC flags
    with clang-only ones;
  - `lineage_generator` modules are skipped when this board config doesn't
    export the variables they need.
- **Camera HAL v1** (`frameworks_av`, `frameworks_base`, `system_core`,
  `device_lineage_sepolicy`): the camera blob only speaks the HAL v1 API,
  which AOSP removed. This restores HALv1 support in cameraserver and
  mediaserver, the `camera2.legacy` shim, the old recording path and the
  HALv1 sepolicy. On top of that:
  - fixes the restored code for current interfaces (`AudioRestriction`,
    `SurfaceType`, the batched and consolidated `configureStreams` calls);
  - keeps `camera2.legacy` out of the public API;
  - fixes the two crashes that stopped camera preview (consolidated
    `configureStreams` rejected, null `multiResConcurrentReadersInfo`).
- **Legacy HIDL HALs** (`hardware_lineage_interfaces`,
  `hardware_libhardware_legacy`, `device_lineage_sepolicy`,
  `frameworks_base`, `frameworks_native`, `frameworks_hardware_interfaces`,
  `system_tools_hidl`):
  - restores the legacy Wi-Fi HIDL HAL (1.0-legacy, with dynamic softAP
    interfaces) and the Wi-Fi headers it builds against;
  - restores the legacy GNSS passthrough HAL, the sepolicy labels for both
    HALs, and `android.frameworks.schedulerservice`;
  - `HintManagerService` no longer crashes when there is no AIDL power HAL;
  - `libperfmgr` is linked statically: the power HAL couldn't find
    `libperfmgr.so`, so it never registered and system_server was killed by
    the watchdog at boot.
- **Sensors for gpsd** (`hardware_lineage_compat`):
  - fixes a `libsensor` null-pointer crash in
    `SensorManager::getSensorList`;
  - `libsensor` gives each sensor event queue a real file descriptor.
    `gpsd` waits for sensor events on `SensorEventQueue::getFd()`, but
    the current sensor bridge only delivers them through a callback, so
    `gpsd` never got any and GPS ran without motion sensors. With the
    shim and SELinux fixes in `device/samsung/gts2-common`, `gpsd` now
    uses the accelerometer, magnetometer and gyroscope.
- **Stability and build fixes** (`frameworks_base`, `frameworks_av`,
  `frameworks_native`, `bootable_recovery`, `system_vold`, `build_make`):
  - `AdvancedProtectionService` no longer crash-loops system_server on a
    feature flag it can't resolve;
  - `FileIntegrity` skips fs-verity, which this kernel lacks, instead of
    logging a stack trace on every settings and permissions write;
  - lmkd no longer exits at every boot: it uses the kernel's low memory
    killer, but tried to start PSI monitoring when ActivityManager asked,
    and this kernel has no PSI;
  - media codec fixes (no crash when a codec fails to load, no leaks when a
    buffer lock times out or an observer dies);
  - missing `<algorithm>`/`<vector>` includes for the current libc++;
  - `link_type_error` downgraded to a warning;
  - fast reboot on legacy devices too;
  - `AnrTimer` reads the process CPU times as 64-bit values: on 32-bit
    Android the nanosecond counters wrapped after 4.3 s, so broadcast,
    service and job timeouts were hardly extended for a process that was
    waiting for a CPU;
  - SystemUI only puts the screen back to sleep after a SystemUI restart
    within the same boot, not after a reboot that started with the screen
    off, which turned the screen off during the boot animation;
  - reverts of the SurfaceFlinger fuzzer removal and of SurfaceFlinger's
    string-free permission check (with a build fix for the latter).

## Changelog

The changes and fixes in each build are in [CHANGELOG.md](CHANGELOG.md).

## Fixes in the device and kernel repos

Some problems are fixed in the forked repos from `exynos5433-24.0.xml`
instead of with patches. They come with `repo sync` and need no
`apply.sh`.

- **Samsung hardware** (`hardware/samsung`):
  - restores macloader and wifiloader;
  - fixes audio/RIL, `libdtbimg` headers and the USB gadget HAL's namespace
    import;
  - disables the IR HIDL service, which was removed upstream (this device
    has no IR blaster);
  - the fingerprint HAL also looks for templates in `/data/biometrics`. The
    old `libbauthserver.so` can't list its own enrollments and stores them
    there, so the HAL found none and every fingerprint was removed at boot.
- **Speaker volume** (`kernel/samsung/universal5433`,
  `device/samsung/gts2-common`):
  - Short sounds such as taps and notifications played at a random volume
    after a pause. The codec driver unmuted the speaker and started the
    stream straight away, while the unmute was still ramping the volume
    up from mute. The driver now waits for the ramp to finish. This
    happened on 23.2 as well, but the louder 24.0 volume curves made it
    much more noticeable.
  - AOSP's ring, notification and alarm curves are made for phone
    speakers, so even the lowest step was loud on the tablet. Ring and
    notifications now use the media curve. The alarm gets its own curve,
    which starts at -40 dB instead of -30 dB but stays well above the
    media curve's -58 dB, so it can still wake you up.
  - The longer AudioFlinger standby time from earlier builds, a first
    attempt at the random volume, is gone: it didn't help.
  - Ring and notifications start at step 3 of 7 instead of AOSP's 5,
    which on the media curve was about 20 dB louder than media at its
    default step.
- **adb over USB** (`kernel/samsung/universal5433`): adbd only does
  asynchronous USB I/O, so the kernel's FunctionFS has AIO support
  backported from Linux 3.16. Two bugs in that backport hit every time adbd
  exits (`adb root`, `adb tcpip`, or any restart):
  - Cancelled requests leaked a reference to their endpoint file, so the
    kernel kept the old adb session open and the new adbd got "Device or
    resource busy" opening USB: USB adb was gone until a reboot.
  - Read data could be copied into the address space of an adbd that had
    already exited, which corrupted memory ("BUG: Bad rss-counter state",
    "Bad page state" in the kernel log, and adbd crashing at its next
    start).
- **Soft reboots with Google apps** (`device/samsung/gts2-common`):
  system_server crashed with "OutOfMemoryError: During transaction with
  Parcel size 0" a few minutes after boot. ART's concurrent copying GC
  reserves twice `dalvik.vm.heapsize` of address space in every Java
  process. With the 512m of the 4 GB phone heap profile that is 1 GB,
  which left the 32-bit system_server about 200 MB of free address space,
  in pieces of at most 29 MB, once Google apps were installed. Large binder
  replies (the launcher's app list, package info) then couldn't grow their
  Parcel. `dalvik.vm.heapsize` is now 256m: system_server has about 1 GB
  free, with a largest free block of over 500 MB. Apps keep their 192 MB
  growth limit.
- **Flag storage** (`device/samsung/gts2-common`): there is no metadata
  partition, so aconfigd never created the flag storage and apps read
  every flag as its default. Settings then crashed on the language page.
  A tmpfs is mounted on `/metadata` at early boot; the flag storage is
  created again at every boot.
- **Navigation bar** (`device/samsung/gts2-common`): the tablet has
  hardware Back, Home and Recents keys, so the on-screen navigation bar is
  off. `qemu.hw.mainkeys=0` forced it on for the LineageOS 19.1 taskbar,
  and LineageOS 24.0 can't switch it off at runtime.
