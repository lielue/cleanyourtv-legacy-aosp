# CleanYourTV Legacy AOSP (Android 6.0 AOSP Fork)

A modified fork of **CleanYourTV Legacy** backported to provide support and backward compatibility for older Smart TVs running **Android AOSP (6.0 Marshmallow / API 23)**, while maintaining full compatibility with modern Android TV and Google TV devices.

---

cleanyourtv-legacy-aosp is a fork of [cleanyourtv-legacy](https://github.com/johnsontsai11/cleanyourtv-legacy), itself a fork of [the original](https://github.com/Gathin23/cleanyourtv). 

<p align="center">
  <a href="https://cleanyour.tv"><img src="https://raw.githubusercontent.com/Gathin23/cleanyourtv/main/docs/banner.png" alt="CleanYourTV. Your TV, minus the ads. Strip the bloatware from any Android TV or Google TV over Wi-Fi and replace the ad-filled home screen with a clean launcher that looks like an Apple TV. No root, no cable, nothing uninstalled, and a one-line restore." width="800"></a>
</p>

---

## 🎯 Motivation & Technical Context

The original *CleanYourTV Legacy* sets a `minSdk 24` (Android 7.0), leaving out a large number of budget Smart TVs from previous generations (such as **Hyundai, Konka, Elife, Miray, AOC**, among others) that run on **Android 6.0 AOSP**.

### Why are these TVs different?
Unlike official **Android TV / Google TV** platforms (which are Google-certified and built from the ground up for D-pad remote navigation), these budget TVs run **Android AOSP (Android Open Source Project)**—essentially **tablet/smartphone Android adapted by OEM board manufacturers** (such as Konka, MStar, or Realtek) to save licensing costs and run on constrained hardware (1 GB – 1.5 GB RAM).

The goal of this fork is to revive these older yet still functional TVs by replacing their heavy factory UI with a lightweight, clean, D-pad-friendly home screen.

---

## 🛠️ Key Changes in this Fork

* **Backward Compatibility (`minSdk 23`):** Lowered the minimum SDK requirement from Android 7.0 (API 24) to **Android 6.0 (API 23)** to allow native installation and execution on legacy AOSP boards.
* **Hybrid Support:** Works smoothly on both non-GMS AOSP environments and certified Android TV / Google TV devices.

<details>
<summary><b>📋 Changes in this fork</b></summary>

```txt
What changed over cleanyourtv-legacy: `minSdk` is 23, and every API 24 call that the legacy fork still
left unguarded is now behind a version check:

- `forceHasOverlappingRendering` (three call sites in `MainActivity.java`: the ambient glow, the hero
  group, and `heroArt`).
- `registerDefaultNetworkCallback` → `registerNetworkCallback` with a plain `NetworkRequest` on API < 24.
- `getLocales` → `Configuration.locale` on API < 24 (two call sites).
- `isUserUnlocked` → assume `true` on API < 24 (no user-locked concept before Android 7). Affects
  `GuardKeep.java`, `GuardRevival.java` and `HomeKeyService.java`.
- `TvInputInfo.isHidden` → helper returning `false` on API < 24 (three call sites).
- `TvInputInfo.loadCustomLabel` → `TvInputInfo.loadLabel` on API < 24 (two call sites). Note: the second
  call site operates on a `TvInputInfo`, not a `TvInputDeviceInfo`; `TvInputInfo.loadLabel(Context)` exists
  since API 21.
- `getTvInputList()` can throw a `NullPointerException` from `ITvInputManager` on this firmware even when
  the manager is non-null; the call is wrapped in a helper that returns `Collections.emptyList()` on NPE,
  and the set is treated as having no `TvInputManager` in that case.
- Missing `import android.os.Build;` in `GuardRevival.java`, `GuardKeep.java` and `HomeKeyService.java`
  after adding the version checks.

`java.time` is desugared into the APK (inherited from cleanyourtv-legacy, about 650 KB, over upstream's
576 KB gate, so CI here allows 704 KB). `getChangedPackages`, `Resources.getFont` and hardware bitmaps stay
guarded below API 26, so the app list is rescanned on every return to Home and the wallpaper stays a
software bitmap. Outfit falls back to Roboto where an XML layout sets it. No new permissions and no
network.
```
</details>

---

## ✅ Tested Devices

This fork has been tested and verified on the following hardware:

### 1. Hyundai H-LED55U602BS2S (OEM Board Compatibility)
* **Hardware / Board:** Konka `MSD6586` (MStar `MSD6586` SoC) — Build: `aosp_hyundai`
* **OS:** Android 6.0 AOSP (API 23)
* **Behavior:** Runs smoothly. Pressing the **Home** button for the first time triggers the native Android launcher picker, allowing you to set CleanYourTV as the default home app (*"Always"*) without strictly needing to disable the stock launcher.
* **OEM Note:** Since this TV uses the **Konka MSD6586** reference board, this APK should also work seamlessly on rebranded equivalents sharing the same hardware (such as **Elife IED55-SUHD** and similar Konka/MStar 4K models). Built-in automatic debloat does not apply on AOSP; manual ADB cleanup is recommended.

### 2. onn. Android TV 4K UHD Streaming Device
* **OS:** Official Android TV / Google TV
* **Behavior:** Fully functional, retaining all standard features of the upstream project.

---

## 📦 Installation (Sideloading)

1. Download the latest `.apk` from the **[Releases](../../releases)** section.
2. Install it on your TV using one of the following methods:
   * **Via Bugjaeger (from an Android phone):** Connect to your TV over ADB, go to the **Packages** tab, tap the **`+`** button, and select the downloaded `.apk`.
   * **Via USB Flash Drive:** Copy the `.apk` to a USB drive, plug it into the TV, and open it using any file manager (you may need to enable *"Unknown sources"* under *Settings > Security*).
