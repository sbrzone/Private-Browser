# 🛡️ Private Browser

A privacy-focused Android browser by **SOBUJ RAHMAN**, built with Kotlin, Jetpack Compose and Mozilla GeckoView, with a black and green hacker theme.

## 📋 Details

| Item | Value |
|---|---|
| Version | 14.12 (versionCode 69) |
| Package | `com.sobuj.privatebrowser` |
| Engine | GeckoView `162.0.20261218144139` |
| Ad blocker | uBlock Origin `1.78.2` |
| APK download size | about 107 MB |

## ✅ Requirements

**To use the app:** Android 10 or newer on a 64-bit ARM (`arm64-v8a`) phone.

**To build:** a GitHub account. No PC or Android Studio is needed. GitHub Actions uses JDK 17, Gradle 9.3.1, Android Gradle Plugin 9.1.1, Kotlin 2.3.0 and compileSdk 37.

## ✨ Features

- **Browsing:** tabs, drag-to-group, split view, find in page, history, bookmarks, home shortcuts, search engine choice (DuckDuckGo, Google, Brave)
- **Privacy:** incognito and burner tabs, containers (Personal, Work, Dev, Research), tracking protection, uBlock Origin, Secure DNS, panic button
- **Security:** app lock, download and external app confirmation, permission prompts, security header check, certificate details
- **Media:** background audio, picture-in-picture, read aloud
- **Tools:** download manager, QR scanner, screenshot, save as PDF, userscript, console / network / cookie viewer, encoder and JWT decoder
- **Extra:** AI assistant (your own API key), backup and restore

## 🚀 Installation

### Install the APK

1. Open **Actions** and select the latest successful run on `main`.
2. Under **Artifacts**, download `PrivateBrowser-main`.
3. Extract the ZIP and open the APK.
4. Allow **Install unknown apps** if Android asks.
5. For background audio, set the app’s battery use to **Unrestricted**.

Downloading artifacts requires a GitHub sign-in, and old artifacts expire.

### Build your own copy

1. Fork this repository.
2. Create a signing key once (for example in Termux):
   ```bash
   pkg install openjdk-17
   keytool -genkeypair -keystore key.jks -storetype PKCS12 -alias browser -keyalg RSA -keysize 2048 -validity 10000
   base64 -w0 key.jks > key.txt
   ```
3. Go to **Settings → Secrets and variables → Actions** and add:
   - `KEY_B64`: the content of `key.txt`
   - `KEY_PASS`: the key password
4. Enable **Actions**, then run **Build APK**.
5. Download and install the artifact.

> ⚠️ Never commit the key or password. Keep an offline backup: without the same key, an installed app cannot be updated.

## 🧩 Architecture

```mermaid
flowchart TD
    User([User]) --> UI[UI: Jetpack Compose]
    UI --> Tabs[TabSessionManager]
    UI --> Features[Features: AI, Media, Tools]
    Tabs --> Engine[BrowserEngineManager]
    Engine --> Gecko[GeckoView]
    Gecko --> Web((Internet))
    Gecko <--> Ext[Built-in extensions: Reader, uBlock]
    Tabs --> Security[Security: Lock, Guard, Permissions]
    Tabs --> Data[(Local storage)]
    Features --> Data
```

### Build pipeline

```mermaid
flowchart LR
    A[Push to GitHub] --> B[Unzip browser.zip]
    B --> C[Get icon and uBlock]
    C --> D[Gradle build]
    D --> E[Sign with secrets]
    E --> F[APK artifact]
```

## 📁 Project structure

```
.github/workflows/build.yml   build and signing
browser.zip                   full source code
└── app/src/main/
    ├── assets/               home page, reader extension
    └── java/com/sobuj/browser/
        ├── MainActivity.kt
        ├── ui/               screens and menus
        ├── engine/           engine and tabs
        ├── security/         lock, confirmations, permissions
        ├── feature/          AI, media, tools
        └── data/             storage, crash log
```

## 🔄 Updating

Raise `versionCode` and `versionName`, update the GeckoView version in `app/build.gradle.kts` and the uBlock version in `build.yml`, then build and test. Engine updates carry security fixes, so check every 1–2 months.

## 🔒 Privacy notes

- History, bookmarks and settings stay on the phone.
- The AI assistant sends page text to the API provider you choose.
- Page translation sends the page link to Google Translate.
- Secure DNS sends lookups to the DNS provider you choose.

## ⚖️ Responsible use

Use the security tools only on websites you own or have permission to test.
