# Rise 🦙

Day planner with real alarms for Android.

- Plan tomorrow tonight (add blocks, or paste a list: `9-10 Mathematics`).
- Loud alarm when each block ends (and starts, after a break). Repeats until you press a button.
- Water llama: separate drop sound, reminders between wake/sleep, one-tap logging from the notification.
- Goal reminders with a third chime, showing your goals and your "why".
- Alarms survive reboot and battery saver (uses `AlarmManager.setAlarmClock`).

## Get the APK (no Android Studio needed)

1. Create a new **private** repo on GitHub and upload everything in this folder (keep the `.github` folder).
2. Open the repo's **Actions** tab, run **Build APK** (it also runs on every push).
3. After ~5 min open the finished run and download **Rise-apk**. Unzip it, send `app-debug.apk` to your phone, tap to install (allow "install unknown apps").

## Or build locally

Open this folder in Android Studio and press Run.

## First run

Open the Goals tab, then tap **Test work alarm** and **Test water sound**, lock the phone, and confirm they ring.
Set battery to **Unrestricted** for the app (on Xiaomi/Oppo/Vivo/Realme also enable Autostart).
