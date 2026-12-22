# Store Listing Metadata — MedPytania (iOS & Android)

Separate, length-validated Polish (`pl` / `pl-PL`) store listing files for **App Store Connect** and **Google Play Console**.

The app's short home-screen label (`app.json` → `expo.name`) is **`MedPytania`** so it doesn't truncate under the icon, while the full marketing name is **`MedPytania: PES, LEK, LDEK i inne`** (note: 33 chars — App Store & Google Play title fields cap at 30 chars, so use **`MedPytania: PES, LEK, LDEK`** [26/30 chars] if a store rejects >30 chars).

## Directory Layout

| Store | File | Limit | Used in |
| --- | --- | --- | --- |
| **iOS** | `ios/name.txt` | 27 / 30 | App Store Connect → *App Information → Name* |
| **iOS** | `ios/subtitle.txt` | 26 / 30 | App Store Connect → *App Information → Subtitle* |
| **iOS** | `ios/keywords.txt` | 97 / 100 | App Store Connect → *Version → Keywords* (no words duplicated from Name/Subtitle) |
| **iOS** | `ios/promotional_text.txt` | 160 / 170 | App Store Connect → *Version → Promotional Text* (editable anytime without review) |
| **iOS** | `ios/description.txt` | 3756 / 4000 | App Store Connect → *Version → Description* (includes all 77 exams + no-ads / no-hidden-costs claims) |
| **iOS** | `ios/support_url.txt` | URL | App Store Connect → *Support URL* |
| **iOS** | `ios/privacy_url.txt` | URL | App Store Connect → *Privacy Policy URL* |
| **Android** | `android/title.txt` | 27 / 30 | Google Play Console → *Main store listing → App name* |
| **Android** | `android/short_description.txt` | 78 / 80 | Google Play Console → *Main store listing → Short description* |
| **Android** | `android/full_description.txt` | 3756 / 4000 | Google Play Console → *Main store listing → Full description* (includes all 77 exams) |

## Marketing Assets (Icon, Screenshots, GIF)

Stored in [`../assets/`](../assets/) (`napkinsail/napkinsail.github.io/cem-quiz/assets/`):
- `icon.png` (`512 × 512` app icon — PES / LEK quiz card)
- `01_glowny_ekran_pes_quiz.png` … `05_podsumowanie_sesji.png` (`1080 × 1920` screenshots for Google Play & landing page)
- `ios-iphone/01_glowny_ekran_pes_quiz.png` … `05_podsumowanie_sesji.png` (`1290 × 2796` App Store Connect iPhone 6.7"/6.5" screenshots)
- `ios-ipad/01_glowny_ekran_pes_quiz.png` … `05_podsumowanie_sesji.png` (`2064 × 2752` App Store Connect iPad 13" screenshots)
- `pes_quiz_features.gif` (animated feature tour)

## How to Use When Publishing

### Option A: Manual Copy & Paste (fastest for first release)
1. **iOS (App Store Connect):**
   - Open your app → **App Information** (language: *Polish*): paste `ios/name.txt` and `ios/subtitle.txt`.
   - Open the new version (e.g. `1.0.0`): paste `ios/promotional_text.txt`, `ios/description.txt`, `ios/keywords.txt`, `ios/support_url.txt`, and `ios/privacy_url.txt`.
   - Upload the 5 PNGs from `assets/ios-iphone/` (`1290 × 2796`) under *iPhone 6.7"/6.5" Display*.
   - Upload the 5 PNGs from `assets/ios-ipad/` (`2064 × 2752`) under *iPad 13" Display*.
2. **Android (Google Play Console):**
   - Open your app → **Grow → Store presence → Main store listing** (*Polish (Poland) — pl-PL*): paste `android/title.txt`, `android/short_description.txt`, and `android/full_description.txt`.
   - Upload `icon.png` and the 5 phone screenshots (`1080 × 1920`) from `assets/`.
   - Under *App content → Privacy policy*, use `https://napkinsail.github.io/cem-quiz/privacy.html`.

### Option B: Automated Upload (Fastlane / CLI)
These files match standard Fastlane directory conventions:
- **iOS (`deliver`):** copy `ios/*.txt` into `fastlane/metadata/pl/` and run `fastlane deliver --skip_binary_upload`.
- **Android (`supply`):** copy `android/*.txt` into `fastlane/metadata/android/pl-PL/` and run `fastlane supply --skip_upload_aab`.

> **Tip:** When adding new exams or specializations in future releases, update `ios/description.txt` and `android/full_description.txt` in the same PR so both store listings stay accurate and under the 4,000-character limit.
