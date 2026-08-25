# Privacy Policy for Sonodoro (Android)

**Last Updated:** August 25, 2026  
**Effective Date:** August 25, 2026  
**Application Name:** Sonodoro  
**Package Name:** `com.ahmedtrooper.sonodoro`  
**Developer:** Md. Ramjan Miah ([@AhmedTrooper](https://github.com/AhmedTrooper))  

---

## 1. Overview & Commitment to Privacy

**Sonodoro** is an acoustic voice-frequency-gated Pomodoro timer designed for active recall, studying aloud, and vocal productivity. 

Your privacy is a fundamental priority. Sonodoro is engineered with an **offline-first, zero-telemetry architecture**. We do **not** collect, store, record, transmit, sell, or monetize your personal data, audio recordings, or usage habits.

---

## 2. Information We Access & How It Is Processed

### A. Microphone & Audio Hardware (`android.permission.RECORD_AUDIO`)

* **Purpose:** Sonodoro requires microphone access solely to perform **real-time on-device acoustic signal processing (DSP)**. It measures audio decibel levels ($dB$) and fundamental frequency formants ($Hz$) to determine if you are actively studying or reciting aloud.
* **Transient & Ephemeral Processing:** Raw audio data is captured in volatile memory (RAM) buffer chunks of 44.1 kHz PCM audio, processed through a fast energy gating algorithm, and **immediately overwritten and discarded**.
* **Zero Audio Recording or Storage:** **Audio is NEVER recorded to permanent device storage (Flash/SSD), NEVER converted to saved audio files, and NEVER transcribed to text.**
* **Zero Audio Transmission:** **Audio data NEVER leaves your physical device.** It is never uploaded to any server, cloud provider, API, or third-party service.

### B. Device Wake State (`android.permission.WAKE_LOCK`)

* **Purpose:** Used via Android's `FLAG_KEEP_SCREEN_ON` and partial CPU wake locks so that your Pomodoro study countdown and completion chimes trigger reliably on your desk without premature display timeout or battery saver interruptions.
* **Data Impact:** No personal data is accessed or collected.

### C. Haptic Feedback (`android.permission.VIBRATE`)

* **Purpose:** Used to deliver physical haptic vibration alerts when a study interval finishes or when a break starts.
* **Data Impact:** No personal data is accessed or collected.

---

## 3. Data Storage & Local Device Database

All application data is strictly stored locally on your device using Android's sandboxed storage (`SharedPreferences` / local SQLite):

* **Acoustic Calibration Profile:** Baseline voice decibel offset, ambient noise floor, and dominant formant frequency.
* **Study Analytics:** Local session history (study mode, session duration in seconds, active vocal study time in seconds, and completion status timestamp).
* **Application Preferences:** Selected color theme (e.g. *Emerald Forest*, *Obsidian Dark*) and custom timer interval lengths.

> [!NOTE]
> You can wipe this data at any time by clearing the app's storage in Android Settings or tapping **Clear History** inside the Analytics screen. Uninstalling the app permanently erases all local data.

---

## 4. Google Play Data Safety Declarations

In compliance with the Google Play Store Data Safety requirements:

| Category | Status | Explanation |
| :--- | :--- | :--- |
| **Data Collection** | **No Data Collected** | Sonodoro does not collect any user data off-device. |
| **Data Sharing** | **No Data Shared** | Sonodoro does not share data with any third parties or ad networks. |
| **Audio Data** | **Ephemeral On-Device Processing Only** | Microphone input is processed in real-time RAM and discarded immediately. It is never saved or transmitted. |
| **Personal Identifiers** | **None** | No names, email addresses, phone numbers, or account IDs are used. |
| **Financial / Payment Info** | **None** | No in-app purchases, payment processors, or financial data. |
| **Location Data** | **None** | No GPS, network, or coarse location is accessed. |
| **Advertising / Tracking IDs** | **None** | No Google Advertising ID (AAID) or device identifiers are collected. |
| **Third-Party SDKs** | **None** | No third-party analytics (e.g. Firebase, AppsFlyer, Mixpanel) or ad networks are embedded. |

---

## 5. Third-Party Services & Network Traffic

* Sonodoro contains **zero third-party trackers, zero advertising SDKs, and zero behavioral analytics**.
* Sonodoro operates **100% offline**. It does not require an active internet connection to execute any of its timer, acoustic calibration, audio synthesizer, or analytics features.

---

## 6. Children's Privacy (COPPA & GDPR-K Compliance)

Sonodoro does not knowingly solicit or collect personal information from children under the age of 13 (or under the applicable age in your jurisdiction). Because Sonodoro does not collect any personal data whatsoever, it is fully compliant with the Children’s Online Privacy Protection Act (**COPPA**) and the General Data Protection Regulation (**GDPR**).

---

## 7. User Control & Permission Revocation

You maintain full control over your device permissions:
* You can grant or revoke microphone access at any time via **Android Settings $\rightarrow$ Apps $\rightarrow$ Sonodoro $\rightarrow$ Permissions $\rightarrow$ Microphone**.
* If microphone permission is revoked, you can still use Sonodoro in **Silent Study Mode** as a standard Pomodoro timer without acoustic gating.

---

## 8. Changes to This Privacy Policy

If we update or modify this Privacy Policy in future releases, the revised policy will be posted in this repository with an updated **Effective Date**.

---

## 9. Contact Information

If you have questions, concerns, or feedback regarding this Privacy Policy or Sonodoro's data practices, please contact the developer:

* **Developer & Maintainer:** Md. Ramjan Miah
* **GitHub:** [@AhmedTrooper](https://github.com/AhmedTrooper)
* **Repository:** [https://github.com/AhmedTrooper/Sonodoro](https://github.com/AhmedTrooper/Sonodoro)
* **Privacy Policy Repository:** [https://github.com/AhmedTrooper/Privacy-Policy](https://github.com/AhmedTrooper/Privacy-Policy)
