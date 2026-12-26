# Unlocking the Airtel Xstream Smart Box (Technicolor HSW4026ATL)

Turning a **suspended / out-of-subscription Airtel Xstream Smart Box** into an open,
ad-free Android TV box — no root, with the bootloader left locked.

> **Status:** draft in progress. Remaining ⏳ item: the exact EnableADB source link.

> ⚠️ **Disclaimer / scope.** This documents what was done on a box that was **bought
> outright** and is **no longer on any Airtel subscription**. It does not bypass DRM for
> paid content, does not unlock the bootloader, and does not touch anything that requires
> an active service. Do this only on hardware you own. You accept the risk of bricking or
> having to factory-reset.

---

## The device

| | |
|---|---|
| Product | Airtel Xstream Smart Box |
| Manufacturer / model | Technicolor **HSW4026ATL** |
| SoC | Broadcom BCM72604 |
| OS | Android 11 (AOSP TV) |
| Build | `RTT4.231228.001` |
| Firmware | `hsw4026atl-5.0.2803-240304` |
| Kernel | 4.9.336 |
| Bootloader | **Locked** (dm-verity, anti-rollback) — left untouched |
| Network name | `XStream_Smart_Box_001` |

> **Note — two devices, don't confuse them.** The box outputs over HDMI to a **Xiaomi Mi
> TV**, which has its *own* Android TV built in. The Mi TV's Android had ADB open out of
> the box; the **Xstream box did not**. Everything here is about the Xstream box.

---

## Why it's locked

Even fully paid for, a suspended box is walled off by two Airtel/operator components:

- **`com.airtel.tv`** — the **gate**. Its `SubscriptionCheckActivity` traps you on the
  subscription / signal-lock screen when there's no active service.
- **`com.tataelxsi.icx`** — the **ICX watcher**. It registers a `PACKAGE_ADDED` receiver
  and, the instant any new app is installed, disables that app's launcher / leanback /
  home activities via `setComponentEnabledSetting`. This is why newly installed apps
  "install" but then have no way to open — their launcher tile is killed on arrival.
  (Component state is per-user.)

On top of that, **USB debugging is greyed out** in Developer Options (operator-locked),
so you can't just turn on ADB the normal way.

**Hardware you'll want on hand:** a **USB (or Bluetooth) keyboard**, a **USB mouse**
(a gaming mouse with a remappable Back button helps), and a **USB stick** for the APK.

---

## The unlock, start to finish

### Step 0 — Factory reset, Wi-Fi, Google setup

Start from a clean slate: factory-reset the box, connect it to Wi-Fi, and complete the
standard Google / Android TV setup. You'll then hit the operator wall.

### Step 1 — Escape the "signal lock / LNB" screen

After Google setup the box drops into the Airtel setup flow and gets stuck at the
**signal lock / LNB** screen (satellite-dish setup it will never pass without service).

With a **keyboard + mouse** attached (mouse **right-click = Back**):

1. Use **right-click (Back)** to poke around the setup dialogs.
2. At the LNB / signal-lock screen, **press and hold `Backspace` + `Delete`**.
3. Press the **Down arrow** a couple of times.
4. Press the **Up arrow** a couple of times.
5. The box jumps to the **home screen**, past the gate.

### Step 2 — Reach the hidden "Allowed Apps" menu

In **Settings → Security & restrictions** there are hidden menu items (including
**Allowed apps**) that are normally not listed — but they **flash on screen for a split
second** each time you open that menu, then vanish before you can select them with the
remote. The trick is to click one *during* the flash, which needs a **mouse and the TV
remote used together**:

1. With the **mouse**, park the cursor hovering exactly over the spot where **Allowed
   apps** flashes up.
2. With the **TV remote**, open **Security & restrictions** (going in and back out
   repeatedly) to make the hidden items flash again each time.
3. The instant the flash appears, **click the mouse** — landing the click on **Allowed
   apps** before it disappears.
4. Pinning down the exact cursor position took **3–4 retries**; once a click lands during
   the flash, **Allowed apps** opens and stays open.

> _Why it works: the items exist and are clickable; the operator UI just doesn't render
> them persistently. A remote can only move focus (and the items vanish before focus
> lands), but a mouse can click an absolute screen position during the brief moment
> they're drawn._

### Step 3 — Break the gate via Allowed Apps

Inside **Allowed Apps**, switch **Airtel Xstream** off. That was the **only** toggle
needed. The screen immediately goes **black** — the operator home is gone. The gate is
now broken, and **Settings** and the **Play Store** become reachable.

### Step 4 — Install a launcher + file manager from a PC browser

Don't fight the on-device UI — push the two apps you need straight from the **web Play
Store** on a computer, signed in to the **same Google account** as the box, targeting
this device:

- **Projectivy Launcher** — the app launcher (ad-free).
- **X-plore File Manager** — needed to open the sideloaded APK from USB.

At **play.google.com**, open each app, click **Install**, and choose the
**XStream Smart Box** as the target device. They install over the air.

> Bonus: because these come **from Play**, Play Protect trusts them and won't later
> remove them (unlike sideloaded APKs — see *Gotchas*).

### Step 5 — Sideload EnableADB via the Projectivy → X-plore share trick

ICX would kill a freshly sideloaded app's launcher tile, so you can't just open EnableADB
after copying it. Instead, piggyback on Projectivy's Accessibility entry and a Share
intent to hand the APK to X-plore:

1. Plug in the **USB stick containing `EnableADB.apk`**.
2. **Settings → Accessibility → Projectivy Launcher → turn it on → open its
   Config / Settings.**
3. In Projectivy's settings, go to **Export backup → Share to another app**.
4. In the share sheet, choose **X-plore**. This foregrounds X-plore.
5. In X-plore, browse to the **USB stick** and **tap `EnableADB.apk`**. Dismiss the Play
   Protect **"App blocked"** popup with **"Got it"** — it still installs.
6. Grant EnableADB **Display over other apps** and **Modify system settings**
   (Settings → apps → special access), then enable the **"ADB Enable v11"** accessibility
   service (Settings → Accessibility).

EnableADB (pkg `com.debloat.adbaccess`) writes `content://com.technicolor.contentprovider`
via its accessibility service, which enables ADB **and network ADB on port 5555** —
without the greyed-out Developer Options toggle.

### Step 6 — Connect from a PC and kill ICX

```bash
adb connect <BOX_IP>:5555      # the box's LAN IP : network-ADB port
# authorize the on-screen prompt once
adb -s <BOX_IP>:5555 shell pm disable-user --user 0 com.tataelxsi.icx
```

With ICX dead, newly installed apps keep their launcher tiles.

### Step 7 — Set Projectivy as the home launcher

```bash
adb -s <BOX_IP>:5555 shell cmd package set-home-activity \
  com.spocky.projengmenu/com.spocky.projengmenu.ui.home.MainActivity
```

(If Projectivy's home activity was disabled while ICX was alive, uninstall and reinstall
it fresh first — now that ICX is gone, its home component comes back enabled.)

### Step 8 — Bring back apps whose launchers ICX had disabled

ICX had disabled the launcher **components** of preinstalled apps (Netflix, YouTube,
Prime, …). This ROM blocks `shell` from re-enabling a component directly, but for
**system apps** a reinstall-for-user resets them to default (enabled):

```bash
adb -s <BOX_IP>:5555 shell pm uninstall --user 0 com.netflix.ninja
adb -s <BOX_IP>:5555 shell pm install-existing com.netflix.ninja
```

Repeat for `com.google.android.youtube.tv`, `com.google.android.youtube.tvmusic`,
`com.amazon.amazonvideo.livingroom`, etc. (Non-system / sideloaded apps instead need a
fresh reinstall from the Play Store.)

### Step 9 — Debloat

```bash
for p in com.airtel.fti ahaflix.tv com.fancode.tv com.uei.uas.airtel ; do
  adb -s <BOX_IP>:5555 shell pm disable-user --user 0 $p
done
```

(Keep Play Store, Play Services, Technicolor core services, and your launcher.)

### Step 10 — Fix the physical Home button

Symptom: the remote's Home button did nothing even though `input keyevent KEYCODE_HOME`
worked. `getevent` showed the key *does* fire (`KEY_HOMEPAGE`, scancode `0x000c0223`) —
it was being **intercepted** by two accessibility services (Projectivy's "override
launcher," trying to open its now-missing home, and Button Mapper). Fix: strip them from
the enabled accessibility list, leaving only what you need:

```bash
adb -s <BOX_IP>:5555 shell settings put secure enabled_accessibility_services \
  com.debloat.adbaccess/com.debloat.adbaccess.AdbService
```

### Step 11 — Lock out OTA / firmware updates

So Airtel can't push a firmware update that re-locks everything (or patches the ADB hole).
These are the firmware-OTA packages — **not** Play, so app updates keep working:

```bash
for p in com.technicolor.enableUpdates com.firmware.update com.technicolor.checkota ; do
  adb -s <BOX_IP>:5555 shell pm disable-user --user 0 $p
done
```

---

## Gotchas learned the hard way

- **Play Protect removes sideloaded apps on reboot.** After a reboot, Play Protect's
  boot scan quietly uninstalled the sideloaded apps it didn't recognize (e.g. a custom
  launcher, X-plore if sideloaded) while leaving **Play-Store-origin** apps (Projectivy)
  and acknowledged ones (EnableADB) alone. Install what you can **from Play**; to keep
  *sideloaded* apps across reboots, turn off "Scan apps with Play Protect" in Play Store
  settings.
- **`shell` cannot change component state** on this ROM (`SecurityException`). Don't try
  to `pm enable` a disabled component; reinstall the app instead (see Step 8).
- **USB debugging == network ADB.** The Developer-Options "USB debugging" toggle is the
  same `adb_enabled` flag that keeps network ADB alive. Turning it off kills your
  `:5555` access. None of the unlock *depends* on ADB staying on (all changes persist),
  but you'd need the EnableADB dance again to get back in.
- **A factory reset undoes everything.** It's the one action that reverses all of this
  and drops you back at the LNB wall.

---

## What persists across reboots (verified)

- ADB on `:5555` (`persist.adb.tcp.port=5555`, `adb_enabled=1`)
- Default launcher = Projectivy; physical Home button works
- ICX, Airtel gate, FTI, UEI, and all three OTA packages — disabled
- Restored app launchers (Netflix, YouTube, Prime, …)

---

## Tools & credits

APKs are **not bundled** here — install from the original sources:

- **Projectivy Launcher** (Spocky) — Google Play / <https://projectivy.app>
- **X-plore File Manager** (Lonely Cat Games) — Google Play
- **EnableADB** — the **EnableGreyedADB** project by **naviyanka** on GitHub
  (<https://github.com/naviyanka/EnableGreyedADB>). Package `com.debloat.adbaccess`,
  label "ADB Enable v11"; the content-provider trick that enables ADB despite a
  greyed-out Developer Options toggle.
