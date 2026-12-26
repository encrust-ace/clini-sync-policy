# Privacy Policy for Quranic

**App Name:** Quranic  
**Package Name:** `in.encrust.dmusic`  
**Effective Date:** December 26, 2026  

Quranic is an offline-first Muslim prayer time alarm application. Your privacy is important to us. This policy explains what information the app accesses, how it is used, and how it is protected.

## 1. Information We Collect
**We do not collect, store, or transmit any personal data to external servers.**

Quranic does not:
- Require an account or login
- Use analytics, crash reporting, or advertising SDKs
- Share or sell any data to third parties

All prayer time calculations (Fajr, Sunrise, Dhuhr, Asr, Maghrib, Isha, and Hijri dates) are performed entirely **on your device**.

## 2. Permissions We Use
Quranic requests only the Android permissions needed to provide prayer times and alarms:

- **Location (`ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION`) — Optional:**  
  Used solely on your device to retrieve your last known coordinates for calculating local prayer times when you choose "Use device location (GPS)". Your location is never sent off your device. You can also select a built-in city or enter coordinates manually without granting location access.
- **Notifications (`POST_NOTIFICATIONS`):**  
  Used to display prayer time alarm notifications and reminders.
- **Exact Alarms (`SCHEDULE_EXACT_ALARM`, `USE_EXACT_ALARM`):**  
  Used to schedule prayer alarms at accurate times.
- **Wake Lock & Vibrate (`WAKE_LOCK`, `VIBRATE`):**  
  Used to briefly wake the device and vibrate when a scheduled prayer alarm fires.
- **Receive Boot Completed (`RECEIVE_BOOT_COMPLETED`):**  
  Used to automatically reschedule your saved prayer alarms after your phone restarts or when the system time/time zone changes.

## 3. Local Data Storage
Your preferences—including your selected city/coordinates, calculation method, Asr juristic method, clock format (12h/24h), and alarm settings—are stored locally on your device using Android `SharedPreferences`.  

You can remove all stored data at any time by clearing the app's storage in Android Settings or uninstalling the app.

## 4. Third-Party Services
Quranic does not integrate with third-party advertising, analytics, or tracking services.

## 5. Children's Privacy
Quranic does not knowingly collect any personal information from children or any other users.

## 6. Changes to This Privacy Policy
We may update this privacy policy from time to time. Any changes will be posted on this page with an updated effective date.

## 7. Contact Us
If you have any questions about this privacy policy, please contact us at:  
**Email:** encrustace@gmail.com
