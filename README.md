# iFruit Launcher

An independently developed, GTA V-inspired Android launcher with customizable phone interfaces, themes, icons, animations and an optional keyboard.

**Release status: Public beta — see Releases for available APKs.**

## Download

**[Go to Downloads & Releases](https://github.com/iFruitDev/iFruit-Launcher/releases)**

You only need **one APK** to install the launcher. You will not need to download the source code, build tools or update metadata.

| File | Required? | What it does |
| --- | --- | --- |
| Launcher `.apk` | **Yes — choose one APK** | Installs the launcher, including its optional built-in keyboard. |
| Standalone theme / asset pack `.zip` | No — planned | Optional images and sounds for separate use. |
| `latest.json` (if included) | No | Metadata read by the in-app updater. |
| Checksums (if included) | No | For manually verifying downloads. |
| Source code (zip / tar.gz) | No | GitHub-generated repository archives; not Android installers. |
 
Available files may vary by release.

**Quick links:** [Installation](#installation) · [Installation help](#having-trouble-installing) · [Updates](#updates) · [Compatibility](#compatibility) · [Optional downloads](#optional-downloads) · [Report a problem](https://github.com/iFruitDev/iFruit-Launcher/issues)

## Installation

1. On your Android phone, open the [Releases page](https://github.com/iFruitDev/iFruit-Launcher/releases).
2. Open the desired published release, expand **Assets** and download its launcher APK. Do not download the source code ZIP.
3. Open the downloaded APK. If Android requests permission to install unknown apps, allow it for the browser or file manager you are using. You can revoke that permission afterward.
4. Confirm installation, then open iFruit Launcher.
5. To use it as your home screen, select iFruit Launcher in Android's default Home app settings.
6. If you want the optional keyboard, enable and select it in Android's keyboard settings.

No PC, USB cable, Android Studio, GitHub account or separate keyboard APK is required for a normal public installation.

### Having trouble installing?

> [!IMPORTANT]
> If the APK downloads successfully but will not install, Android's installation permissions may be blocking it. Only download the launcher APK from the official [Releases page](https://github.com/iFruitDev/iFruit-Launcher/releases).

1. Open your phone's **Files / File Manager** app and find the APK in **Downloads**.
2. Tap the APK. If prompted to allow installation from this source, review the permission and grant it only to the app you are using, if you trust the download and are authorized to install it.
3. Return to the APK and tap **Install**. Revoke the temporary installation permission afterward.

| Phone | Where to check |
| --- | --- |
| Samsung Galaxy | Search Settings for **Install unknown apps**. If Auto Blocker is preventing installation, see [Samsung's official Auto Blocker guidance](https://www.samsung.com/us/support/answer/ANS10003636/). |
| Realme (UI 3.0 / 4.0) | Settings → Password & Security → System security → Installation sources. Select the file manager you are using. [Realme support](https://www.realme.com/in/support/kw/doc/2042391). |
| Other Android phones | Search Settings for **Install unknown apps** or **Installation sources**. [Android support](https://support.google.com/android/answer/9457058). |

Settings names vary by device and Android version. Keep Google Play Protect enabled, do not ignore malware warnings, and do not bypass parental, school or work device restrictions. If you change a security setting on your own device, restore it afterward.

**Still not installing?** Make sure the download is a complete `.apk` file, not a ZIP. Try downloading it again from Releases. If it still fails, [report the problem](https://github.com/iFruitDev/iFruit-Launcher/issues) with your phone model, Android version, launcher version and exact installation error (or a screenshot with personal information removed). Do not uninstall an existing copy before backing up your settings.

## Updates

The in-app GitHub update channel is in development. Until wireless updates are verified, use the official [Releases page](https://github.com/iFruitDev/iFruit-Launcher/releases) for published APKs.

Install newer compatible APKs over the existing app rather than uninstalling. Android requires the same application ID and a compatible signing certificate. Export your settings before switching from an experimental build or a differently signed APK; uninstalling can delete app data.

## Compatibility

- Android 8.0 (API 26) or newer; the current development build targets Android 15 (API 35).
- Designed for a range of manufacturers, display densities and screen sizes.
- Compatibility with every device, foldable, tablet and newer Android version has not yet been verified. System gestures, permissions and battery restrictions can vary.

## Optional downloads

A standalone collection of approved wallpapers, icons, ringtones and notification sounds is planned for people who want to use them without installing the launcher. No public asset pack is available yet. These downloads will be clearly marked optional, separate from the app update channel, and accompanied by source and license information. Original game extractions and other third-party material will only be redistributed if the relevant permissions allow it.

## Report a problem

[Open an issue](https://github.com/iFruitDev/iFruit-Launcher/issues) with the launcher version, Android version, device model and steps to reproduce. Remove private messages, account details and other personal information from logs and screenshots.

## For developers

**Development model:** AI-assisted development · Planned open-source release

The project is intended to become open source. The launcher source code and its open-source license have not yet been published; this repository currently serves as the public distribution and feedback hub. GitHub's automatically generated repository ZIP and tar.gz files are not currently the Android Studio project. Source and license links will be added when available. Third-party proprietary assets are not covered by the planned code license and will not be included in the open-source distribution without appropriate permission.

### AI development disclosure

This project is developed with substantial assistance from ChatGPT, including AI-generated and AI-assisted code, interface design, documentation and troubleshooting. Development is directed by the project maintainer, with human testing and feedback. AI assistance does not guarantee that the software is free of bugs or security issues.

## About this project

iFruit Launcher is an unofficial fan project and is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive. Third-party names and artwork belong to their respective owners.
