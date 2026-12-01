# Hyundai H-LED55U602BS2S (Konka MSD6586), Android 6 version

This is a device report, **not a debloat list**: the
shell user cannot disable anything on this firmware, so nothing was disabled. It also records what this repo's
launcher needed to run on Android 6; that build is a local copy, not something this repository ships.

The set is a Hyundai-branded 55" 4K TV manufactured by Konka (MSD6586 board). The retail label was missing;
the model was identified from the stock launcher's visual identity and from the build fingerprint, which
matches the Elife IED55-SUHD and other Hyundai HYLED sets on the same platform.

| Field | Observed value |
|---|---|
| Retail model | Hyundai H-LED55U602BS2S |
| Manufacturer | Hyundai Group Co., Ltd (manufactured by Konka) |
| `ro.product.model` | *(empty)* |
| `ro.product.name` | `aosp_hyundai` |
| `ro.product.manufacturer` | `Hyundai Group Co., Ltd` |
| Board | Konka MSD6586 family (inferred from `TVOS-04.14.030.02.05` fingerprint) |
| Android / SDK | `6.0` / `23` |
| Build | `KONKA/aosp_hyundai/hyundai:6.0/MRA58K/TVOS-04.14.030.02.05:userdebug/dev-keys` |
| Display | 55" 4K (3840x2160) |
| Stock Home | Konka/Hyundai launcher (package name not captured) |

## Connecting

Developer options → **USB debugging**. ADB works over the network on the usual port with the standard
"Allow USB debugging?" prompt. No root is needed for any of the steps below.

## Nothing can be disabled

The same as on the [Wanbo T2 Max](wanbo-t2-max-android6.md) and the [Xiaomi Mi TV 4S](xiaomi-mitv4-ansm0.md),
the other Android 6 sets here. `cmd` does not exist yet on Android 6, and `pm query-activities` is unknown.
The build is `userdebug`, so `adb root` would probably work, but it was not tried.

## Running the launcher on Android 6

This repo's launcher has `minSdk 26`, so `pm install` fails with `INSTALL_FAILED_OLDER_SDK`
([TROUBLESHOOTING](../TROUBLESHOOTING.md)). A copy built with `minSdk 23` runs on this TV after these
changes, all found with `lintRelease` or on the device:

- `coreLibraryDesugaring` (`com.android.tools:desugar_jdk_libs`) for `java.time` and `java.util.function`.
- API 24 calls behind a version check:
  - `forceHasOverlappingRendering` (three call sites in `MainActivity.java`: the ambient glow, the hero
    group, and `heroArt`).
  - `registerDefaultNetworkCallback` → `registerNetworkCallback` with a plain `NetworkRequest` on API < 24.
  - `getLocales` → `Configuration.locale` on API < 24 (two call sites).
  - `isUserUnlocked` → assume `true` on API < 24 (no user-locked concept before Android 7). Affects
    `GuardKeep.java`, `GuardRevival.java` and `HomeKeyService.java`.
  - `TvInputInfo.isHidden` → helper returning `false` on API < 24 (three call sites).
  - `TvInputInfo.loadCustomLabel` → `TvInputInfo.loadLabel` on API < 24 (two call sites). Note: the second
    call site operates on a `TvInputInfo`, not a `TvInputDeviceInfo`; `TvInputInfo.loadLabel(Context)`
    exists since API 21.
- **`getTvInputList()` NPE guard**: on this firmware `getSystemService(TV_INPUT_SERVICE)` returns a manager,
  but `getTvInputList()` can throw a `NullPointerException` from `ITvInputManager`. The copy wraps the call
  in a helper that returns `Collections.emptyList()` on NPE, and treats the set as having no
  `TvInputManager` in that case.
- Missing `import android.os.Build;` in `GuardRevival.java`, `GuardKeep.java` and `HomeKeyService.java`
  after adding the version checks.

With these changes, the following worked:

- **Home**: the stock home cannot be disabled, but the first Home press offers a chooser, and **Always**
  kept the new launcher after a reboot.
- **Tiles**: the launcher lists the installed apps and they open.
- **Pills**: the network and settings pills open their destinations.
- **Idle clock**: it comes up over a wallpaper.
- **Navigation**: smooth on this set; no ANR or jank observed in short sessions.

Not tested: a physical remote for more than a few minutes, several days of use, and `ClockDream` as the
system screensaver.

## Known issues

- **Settings returns to the stock launcher on Back/Exit**: leaving the system Settings app with the Back or
  Exit key sends the user to the Konka/Hyundai stock launcher instead of CleanYourTV. The Home key on the
  remote does open CleanYourTV correctly, and the launcher preference is preserved across reboots. The
  behaviour is consistent with the Settings app launching the `CATEGORY_HOME` intent in a way that bypasses
  the user's launcher preference, which is a firmware quirk and not something the launcher can override
  without modifying the Settings app itself. Navigating to Settings is infrequent enough that this was
  accepted as a limitation.
