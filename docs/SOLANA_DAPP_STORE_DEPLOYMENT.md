# Deploying Maia to the Solana dApp Store

This guide covers everything required to package, sign, and submit **Maia** (`app.heymaia`) to the **Solana dApp Store** (`https://publish.solanamobile.com`) for Solana Seeker and Saga devices, based on the official [Solana Mobile dApp Store documentation](https://docs.solanamobile.com/dapp-store/intro).

---

## 1. Can We Bundle Gemma Directly Inside the APK?

**Yes.**

| Requirement | Solana dApp Store Spec | Maia Status |
| :--- | :--- | :--- |
| **Package Format** | Signed release **`.apk`** only (`.aab` is **not** supported) | Needs a `solana` Gradle flavor (see Section 2) |
| **Max APK Size** | Up to **2 GB** (no strict lower cap; keep reasonable for mobile) | `gemma3-1b-it-int4.task` (**529 MB**) + `universal_sentence_encoder.tflite` (**5.8 MB**) → **~560–580 MB** total APK |
| **ABI / SDK** | `arm64-v8a` required · Android API 33+ | Supported (`arm64-v8a`, modern targetSdk) |
| **Crypto / MWA Requirement** | Non-wallet apps are allowed; Mobile Wallet Adapter (MWA) is optional if the app does not connect to a wallet | Eligible as a 100% offline, privacy-first AI companion |
| **Fees & Commission** | **\$0 listing fee · 0% commission** (only tiny SOL network gas to mint Publisher/App/Release NFTs) | Fund a dedicated publisher wallet with ~0.05 SOL |

> **Why this is great for Maia:** Bundling Gemma directly inside the Solana APK preserves Maia's **zero `INTERNET` permission** architecture on Seeker/Saga without needing Google Play Asset Delivery or a remote model CDN.

---

## 2. Critical Build Change: `playStore` vs. `solana` Flavors

Right now, `app/build.gradle.kts` ships the model weights through Google Play Asset Delivery (`assetPacks += listOf(":model_pack")`).

- **Google Play** takes an `.aab` (`bundleRelease`) and merges `:model_pack` at install time.
- **Solana dApp Store** requires a standalone **`.apk`** (`assembleRelease`), which **does NOT include `:model_pack` assets automatically**.

### Recommended Gradle Setup (`app/build.gradle.kts`)

Add a `distribution` flavor dimension with two flavors (`playStore` and `solana`) so both stores build cleanly from the same codebase:

```kotlin
android {
  // Prevent Android from compressing large ML model weights inside the APK
  // (keeps APK build fast and allows zero-copy mmap loading).
  androidResources {
    noCompress += listOf("task", "tflite")
  }

  flavorDimensions += "distribution"
  productFlavors {
    create("playStore") {
      dimension = "distribution"
      // Uses :model_pack via Play Asset Delivery (.aab)
    }
    create("solana") {
      dimension = "distribution"
      // Restrict to arm64-v8a to keep the standalone APK lean
      ndk {
        abiFilters += listOf("arm64-v8a")
      }
    }
  }

  sourceSets {
    getByName("solana") {
      // Bundle Gemma + USE weights directly inside the standalone APK
      assets.srcDir("${rootDir}/model_pack/src/main/assets")
    }
  }
}
```

> **Note on `assetPacks`:** Only attach `assetPacks += listOf(":model_pack")` for the `playStore` flavor (or build Play Store with `:app:bundlePlayStoreRelease` and Solana with `:app:assembleSolanaRelease`). Verify that `context.assets.open("models/gemma3-1b-it-int4.task")` resolves cleanly in the `solana` APK on a physical device before uploading.

---

## 3. Dedicated Signing Keystore (Do NOT Reuse Google Play Key)

Solana dApp Store **strictly prohibits reusing your Google Play signing or upload key**, and every future update must be signed with the exact same Solana key forever.

1. Generate a dedicated keystore outside the git repo:
   ```bash
   keytool -genkey -v \
     -keystore ~/keystores/maia-solana-dapp-store.jks \
     -keyalg RSA -keysize 2048 -validity 10000 \
     -alias maia-solana
   ```
2. Back up `maia-solana-dapp-store.jks` and its passwords in a password manager (losing it permanently prevents publishing updates).
3. Configure a `solanaRelease` signing config via environment variables (`SOLANA_KEYSTORE_PATH`, `SOLANA_STORE_PASSWORD`, `SOLANA_KEY_PASSWORD`) and build:
   ```bash
   SOLANA_KEYSTORE_PATH=~/keystores/maia-solana-dapp-store.jks \
   SOLANA_STORE_PASSWORD="..." \
   SOLANA_KEY_PASSWORD="..." \
   ./gradlew :app:assembleSolanaRelease
   ```
4. Verify the output APK is release-signed (not debug-signed) and contains the bundled models:
   ```bash
   apksigner verify --print-certs app/build/outputs/apk/solana/release/app-solana-release.apk
   unzip -l app/build/outputs/apk/solana/release/app-solana-release.apk | grep assets/models
   ```

---

## 4. Required Store Listing Assets & URLs

| Asset / Field | Solana dApp Store Requirement | Maia Status / Action |
| :--- | :--- | :--- |
| **App Icon** | `512 × 512 px` PNG, **solid background (no transparency)** | Ready — `docs/images/play-store-icon-512.png` verified `512 × 512`, `hasAlpha: no` |
| **Promotional Banner** | **`1200 × 600 px`** PNG/JPG | Ready — `docs/images/solana-dapp-store-banner-1200x600.png` (`1200 × 600`) |
| **Screenshots** | **4 to 8 screenshots** | Ready — `docs/images/screenshots/` has 8 Pixel 7 screenshots |
| **Public Website** | Live HTTPS URL | Ready (`https://heymaia.app` or GitHub Pages) |
| **Privacy Policy & Terms of Service** | Publicly reachable HTTPS URLs | **Action needed** — ensure both Privacy Policy and Terms of Service URLs are live |

---

## 5. Step-by-Step Publisher Portal Submission

1. **Create Publisher Account:** Sign up at [publish.solanamobile.com](https://publish.solanamobile.com) and verify your email.
2. **Create Publisher Profile & Complete KYC/KYB:** Choose Individual or Organization, enter your public website, and complete identity verification (required before submitting a dApp).
3. **Connect a Dedicated Solana Wallet:** Install Phantom or Solflare, create a clean wallet dedicated solely to publishing, and fund it with **~0.05 SOL** for on-chain Publisher/App/Release NFT minting gas.
4. **Create New dApp Listing:** Go to **Add a dApp → New dApp**, enter Maia's title, short/long descriptions, category, website, Privacy Policy, and Terms of Service URLs.
5. **Upload Media & Signed APK:** Upload the `512 × 512` icon, `1200 × 600` banner, 4–8 screenshots, and `app-solana-release.apk`.
6. **Mint & Submit for Review:** Approve the on-chain NFT minting transactions in your publisher wallet and submit into the Solana Mobile review queue.

---

## 6. Pre-Submission Checklist

- [x] Add `playStore` / `solana` flavors to `app/build.gradle.kts` with `noCompress += listOf("task", "tflite")`
- [ ] Generate and securely back up `maia-solana-dapp-store.jks`
- [ ] Build `app-solana-release.apk` and verify `assets/models/gemma3-1b-it-int4.task` + `universal_sentence_encoder.tflite` are present and uncompressed
- [ ] Sideload `app-solana-release.apk` onto Pixel 7 (`adb install`) and verify offline chat, biometric lock, and memory work cleanly with zero Play Services dependency
- [x] Export a `1200 × 600` promotional banner (`docs/images/solana-dapp-store-banner-1200x600.png`) and confirm `512 × 512` icon has a solid background
- [ ] Confirm live HTTPS URLs for Website, Privacy Policy, and Terms of Service
- [ ] Complete KYC on [publish.solanamobile.com](https://publish.solanamobile.com), connect a dedicated Solana wallet (~0.05 SOL), upload APK, and submit
