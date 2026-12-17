# Privacy Policy — Syllabus Planner

**Effective Date:** December 17, 2026  
**App Name:** Syllabus Planner  
**Package Name:** `com.rtx.syllabusplanner`

## 1. Overview

Syllabus Planner is an offline-first student study planning application. Your privacy is fully respected: **the app does not collect, transmit, sell, or share any personal or usage data.**

## 2. Data Storage & Offline Operation

- **100% Offline:** Syllabus Planner does not declare the Android `INTERNET` permission and cannot connect to the internet or communicate with any remote server.
- **Local On-Device Storage Only:** All syllabus topics, study start/finish dates, notes, completion status, and your light/dark theme preference are stored solely on your device inside a private SQLite database (`syllabus_planner.db`).
- **Android Auto Backup:** If Android device backup is enabled in your device's system settings, Android's built-in backup service may back up your local `syllabus_planner.db` database to your personal Google Drive backup account so your study plan survives device migration or reinstallation. The app developer has no access to your backups.

## 3. Third-Party Services, Analytics, and Ads

Syllabus Planner contains:
- **No** analytics or crash-reporting SDKs
- **No** advertising SDKs or Advertising ID usage
- **No** user accounts, logins, or cloud servers owned by the developer
- **No** third-party tracking of any kind

## 4. Permissions

Syllabus Planner requests **zero** Android runtime or install-time permissions.

## 5. Data Deletion

Because all data lives exclusively on your device, you have complete control over it at all times:
- Delete individual syllabus topics inside the app (tap a topic → **Delete** → confirm).
- Clear all app data via **Android Settings → Apps → Syllabus Planner → Storage & cache → Clear storage**, or uninstall the app.

## 6. Children's Privacy

Syllabus Planner does not collect any personal information from anyone, including children under 13 (or the applicable age in your jurisdiction).

## 7. Contact

If you have questions about this privacy policy, please contact the developer via the support email listed on the Google Play Store listing page.

---

# Google Play Console — Data Safety Form Answers

Use these exact responses when filling out **App content → Data safety** in Google Play Console:

1. **Overview / Data collection and security:**
   - **Does your app collect or share any of the required user data types?** → **No**
   - *(Note: Once you select **No**, Google Play marks the app as collecting/sharing no user data and skips per-type data breakdowns.)*
2. **If prompted about encryption / deletion:**
   - **Is all of the user data collected by your app encrypted in transit?** → Not applicable (no data is collected or transmitted off-device).
   - **Do you provide a way for users to request that their data is deleted?** → Not required when no user data is collected (users can delete topics in-app or clear app storage).
3. **Privacy Policy link:**
   - Host `privacy-policy.md` (or an HTML version on GitHub Pages / your website) and paste the public HTTPS URL into **App content → Privacy policy**.
