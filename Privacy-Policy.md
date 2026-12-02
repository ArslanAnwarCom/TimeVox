# Privacy Policy for TimeVox

**Effective Date:** December 2, 2026  
**Last Updated:** December 2, 2026  
**App Name:** TimeVox  
**Package Name:** `com.arslananwar.timevox`  
**Developer:** Arslan Anwar  

---

## 1. Overview

Thank you for using **TimeVox**, an Android speaking clock application developed by Arslan Anwar. Your privacy is important to us. TimeVox is designed to operate **entirely offline** on your device—we do not collect, transmit, sell, or share any of your personal information.

This Privacy Policy explains what data TimeVox accesses on your device, why specific Android permissions are requested, how your preferences are stored, and how you can contact us.

---

## 2. Information We Do Not Collect

TimeVox does **not** require an account, login, or internet connection. Specifically, TimeVox:

- Does **not** request internet or network access permissions (`INTERNET` is not used by the app).
- Does **not** collect, store on external servers, or transmit any personally identifiable information (such as your name, email address, phone number, or contacts).
- Does **not** collect location data, device identifiers, advertising IDs, or usage analytics.
- Does **not** record audio or access your device's microphone. All time announcements and chimes use pre-recorded audio files bundled directly inside the app.
- Does **not** include any third-party advertising, analytics, tracking, or crash-reporting SDKs.

---

## 3. Data Stored Locally on Your Device

TimeVox stores only your app configuration preferences locally on your device using Android's `SharedPreferences` (stored in Android's device-protected storage so scheduled announcements can resume immediately after a device restart, including before unlock).

The preferences stored locally include:

- Announcement interval (Off, 5 Minutes, 15 Minutes, 30 Minutes, or 1 Hour)
- Active hours schedule settings (enabled/disabled, start time, and end time)
- Selected voice and chime sound, and whether voice or chime playback is enabled
- Preferred time format (12-hour or 24-hour)
- Selected output audio volume channel (Alarm, Media, Notification, Ringtone, or Accessibility)

These settings never leave your device through TimeVox.

### Android Auto Backup & Device Transfer
TimeVox supports Android's built-in backup and device-to-device transfer features (`allowBackup`) so your app preferences can be restored if you reinstall the app or switch to a new Android device. If you have Google Backup enabled in your Android system settings, Android may back up your TimeVox preference file to your personal Google account. This process is managed entirely by the Android operating system and your device settings; the developer has no access to your backup data.

### Deleting Your Local Data
You can delete all locally stored TimeVox preferences at any time by:
- Opening **Android Settings → Apps → TimeVox → Storage → Clear data** (or **Clear storage**), or
- Uninstalling TimeVox from your device.

---

## 4. Permissions We Request and Why

TimeVox requests only the Android permissions necessary to reliably display and announce the time according to your schedule:

| Permission | Purpose |
| :--- | :--- |
| **Foreground Service & Media Playback** (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`) | Keeps TimeVox active in the background so scheduled time announcements play reliably even when the app is closed or your screen is locked. |
| **Notifications** (`POST_NOTIFICATIONS`) | Displays a low-priority ongoing status notification while scheduled announcements are active, as required by Android for foreground services. |
| **Exact Alarms** (`SCHEDULE_EXACT_ALARM`, `USE_EXACT_ALARM`) | Schedules precise alarm triggers so time announcements occur accurately on your selected interval boundaries, including while the device is idle. |
| **Run at Startup / Boot Completed** (`RECEIVE_BOOT_COMPLETED` and Direct Boot) | Automatically restores your scheduled announcements after a device reboot, app update, or system clock/time-zone change. |
| **Prevent Phone from Sleeping** (`WAKE_LOCK`) | Briefly keeps the device CPU awake while rescheduling alarms after a reboot or while playing a time announcement or vibration so playback is not interrupted when the screen is off. |
| **Control Vibration** (`VIBRATE`) | Provides a 3-second vibration alert instead of spoken audio when Notification or Ringtone volume is selected and your device is set to Silent or Vibrate mode. |
| **Ignore Battery Optimizations** (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`) | Optional permission allowing you to exempt TimeVox from aggressive background battery restrictions so scheduled announcements are not blocked by the operating system. |

TimeVox also reads your device's local clock, date, time zone, and audio ringer/volume state strictly on-device to display and announce the accurate time and respect silent/vibrate mode. None of this information is logged externally or shared.

---

## 5. External Links and Direct Communications

The **About** screen in TimeVox provides optional buttons that open external applications on your device if you choose to tap them:

- **Visit Website (`https://ArslanAnwar.com`):** Opens the developer's website in your device's web browser.
- **Send Email (`hello@arslananwar.com`):** Opens your device's email app so you can voluntarily contact the developer for support or feedback.

If you choose to visit an external website or send us an email, those interactions take place outside of TimeVox. Any information you include in an email (such as your email address and message) will be used solely to respond to your inquiry or support request and will not be sold or shared with third parties.

---

## 6. Third-Party Services & App Stores

TimeVox itself does not integrate any third-party tracking, analytics, or advertising services. However, if you download TimeVox through the **Google Play Store** (or another distribution platform), that platform may collect standard app download, device, or diagnostic information in accordance with its own privacy policy (for example, the [Google Privacy Policy](https://policies.google.com/privacy)).

---

## 7. Children's Privacy

TimeVox does not collect any personal information from any users, including children under the age of 13 (or the applicable minimum age in your jurisdiction). Because no personal data is collected or transmitted, TimeVox is safe for users of all ages.

---

## 8. Data Security

Because TimeVox operates offline and stores only non-personal app settings locally within Android's private application storage, your data remains protected by your device's built-in operating system security controls.

---

## 9. Changes to This Privacy Policy

We may update this Privacy Policy from time to time—for example, if new features are added in future versions of TimeVox. Any updates will be reflected by revising the **"Last Updated"** date at the top of this policy and publishing the updated version alongside the app and/or on our website. We encourage you to review this Privacy Policy periodically.

---

## 10. Contact Us

If you have any questions, concerns, or requests regarding this Privacy Policy or TimeVox, please contact:

- **Developer:** Arslan Anwar  
- **Email:** [hello@arslananwar.com](mailto:hello@arslananwar.com)  
- **Website:** [https://ArslanAnwar.com](https://ArslanAnwar.com)
