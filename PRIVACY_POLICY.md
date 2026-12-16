# Privacy Policy for Edge Actions

**Effective Date:** December 2026

**Edge Actions** (`com.atitkilawat.edgeactions`) is a lightweight Android utility built by Atit Kilawat. Your privacy is fundamental to how the app is designed.

## 1. Data Collection
Edge Actions **does not collect, store, transmit, or share** any personal, sensitive, or usage data.
- No analytics or crash-reporting SDKs
- No advertising networks
- No user accounts or servers

## 2. Use of Android Accessibility Service
Edge Actions requests the Android Accessibility Service permission strictly to:
- Render an invisible edge gesture strip on your screen
- Execute user-triggered device actions (volume adjustment, lock screen, and power menu)

Edge Actions sets `canRetrieveWindowContent="false"` and does **not** read screen content, text inputs, passwords, notifications, or any other user activity.

## 3. Local Preferences
App preferences (such as left/right edge selection, haptic feedback, and onboarding state) are stored locally on your device using Android `SharedPreferences` and never leave your device.

## 4. Contact
If you have any questions about this Privacy Policy, please open an issue in this repository or contact the developer via the Google Play Store listing.
