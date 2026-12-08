# Dispatch Crew downloads

## DropZone Dev tablet pilot

**New tablet:** [Download the DropZone Dev starter APK](https://github.com/onpremdev/dispatch-crew-downloads/releases/download/dev-v0.3.21/dispatch-crew-dev-0.3.21-android.apk) for Android 9 or later. This is [Dev 0.3.21+51](https://github.com/onpremdev/dispatch-crew-downloads/releases/tag/dev-v0.3.21). It installs alongside the Company app and does not move your saved forms or photos. Keep the Company app and its data in place.

**Already have DropZone Dev?** Tap the **App updates** icon at the top of the app. You can open it from the sign-in screen too. Read the **Installed** version and build before reporting a problem. Tap **Check for updates** to look for a newer Dev build. Save any open work before you install an update. GitHub's **Latest** badge is not the Dev channel.

**If sign-in or the first work download fails, check the crew assignment.** Ask Dispatch Admin to verify that the existing account is enabled, has the Crew role, and is assigned to the intended active crew in the correct organization. Dispatch can accept a password before the account has a crew assignment. If the account is not assigned, turning off 30-day sign-in won't give it work access. Ask Admin to confirm the assignment before retrying.

**If 30-day sign-in setup still fails after the crew check, try online-only on a new tablet.** Turn off **Keep crew logged in for 30 days**. Enter your password again, tap **Sign in** while connected, then download work with your authorized crew account. On a tablet that already has offline sign-in, a successful online-only sign-in replaces that tablet's saved offline sign-in. Drafts, photos, and queued work stay in the app. If the tablet still needs offline sign-in, use a different authorized tablet for the live check or ask Dispatch Admin to check remembered devices first.

**After Dispatch changes your assigned crew:** Sign in again to open the new crew. Drafts, photos and queued work from the previous crew stay on the tablet, but they do not appear in the new crew. Do not uninstall or clear app data to get them back. Ask Dispatch Admin how to finish old work if you no longer have access to the previous crew.

### Check the tablet against live Dispatch

**Before adding a crew to the live test**, have Dispatch Admin confirm it's eligible for live schedules in Mobile. An active Crew account can sign in and download basic work without a live schedule. For a useful comparison, choose a crew and date with a scheduled visit in Dispatch Calendar. You can install Dev on other tablets while this is being checked.

1. Keep the tablet online. On the sign-in screen, open **Help** and scroll to **HTTPS Dispatch server**. Confirm it is `https://dispatch.onpremservices.com:8443`. If a different address is saved, clear any typed password before replacing the address. Close **Help** and sign in with the local Dispatch username and password assigned to you.
2. In **My Work**, tap **Download work**. Wait for the download to finish without an error. Check the crew name at the top of the screen. If it is wrong or missing, report what the tablet shows before comparing schedules.
3. **If you see Crew Cards**, open it, select **Day**, and tap **Today**. Clear search and filters. Open **Work info**. **Dispatch work checked** must show a time from this test, **Snapshot expires** must be in the future, and **Source** must start with **Verified for this snapshot**. If a check fails, the package is expired, or work is unverified or retained, report **schedule not verified**. A recent contact time does not prove that the schedule source is current.

   **If you only see Today, This week, and All downloaded**, use **Today**. This basic view has no **Work info** in Dev51. Report whether sign-in and download succeeded. Record the crew name and the **Last package** time or revision. Report **schedule not verified**, even if the visible rows match. An empty basic list is not a confirmed zero.
4. In Dispatch, open **Calendar** for the same crew and Eastern date. Compare each dated visit with the tablet. Use Calendar, not the Queue total. One ticket can contain more than one visit. Leave out **Day not set** and closed-ticket history. Reopen any ticket that was open before the download. If either view has unverified schedule coverage, report the visible match or difference as partial. Report a confirmed zero only when both show zero dated visits with verified coverage.

Send the test owner one private result. For each tablet, report installation, sign-in, work download, and Calendar comparison separately. An install alone doesn't confirm live work. Include the tablet label, app build, Eastern test date and time, and the expected and displayed crew. Include the **Source** and **Snapshot expires** values, or **Last package** if you see the basic view. Include both dated-visit counts when available. Say whether the visits matched, differed, or were not verified. If sign-in or download fails, name the step and send the exact on-screen error instead of counts. Do not send passwords, ticket IDs, customer details, or screenshots that show them.

## Company pilot reference

If you already use the Company app, keep using that app's **App updates**. The original Company 0.2.2 download and instructions below are retained for reference. They are not for Dev tablets.

[Download Dispatch Crew 0.2.2 for Android](https://github.com/onpremdev/dispatch-crew-downloads/releases/download/v0.2.2/dispatch-crew-0.2.2-android.apk) · [Release details](https://github.com/onpremdev/dispatch-crew-downloads/releases/tag/v0.2.2)

Company pilot: Android 9 or later. This is a company-signed release APK; initial installation can be completed by your administrator over USB. The application source stays private. This repository publishes only APKs and public version information, never accounts, customer work or private signing keys.

## Sign in

Server: `https://dispatch.onpremservices.com:8443`

Use your own administrator-created Dispatch account with the crew role and assigned crew. No username, password or access to Dispatch data comes with this download. Download work while connected, fill downloaded forms offline, then sync. A server receipt confirms submission; manager approval and downstream processing are separate.

## Updates before Play Store

The company flavor checks the public GitHub channel and automatically downloads verified updates when connected. Finish your form, open **App updates**, choose **Install update**, and confirm in Android. On the first update, Android may ask you to allow updates from Dispatch Crew. Installation requires your confirmation; it is not unattended. Background checks run on Android's schedule and may be delayed by battery or network restrictions. A manual **Check for updates** is also available.

The updater validates the actual APK package, increasing version, SHA256 and company signing certificate. Existing forms, photos and queued work remain in the same app storage. Never uninstall or clear app data to repair an update problem.

Older 0.1.x prototype installations use a different signing identity and need the administrator's one-time USB bootstrap before receiving company-signed updates. Do not install a differently signed APK over unsynced work or uninstall to bypass a signature error. The reviewed bootstrap preserved a queued fictional form/photo on a Galaxy Tab A9; other devices need their own acceptance check.

Public release/feed and full download checksum are verified. Version0.2.2 changes only the version number for remote-update acceptance; app code and dependencies match the USB-tested0.2.1 build. The new tablet retains0.2.1 so it can receive0.2.2 remotely after joining Wi-Fi. Physical remote-update acceptance is still pending that connection. Existing form, provider and billing acceptance holds remain separate from distribution.

## Release identity

Version: **0.2.2 (22)**  
Size: **61,054,018 bytes**  
APK SHA256: `2e8f18177f2e6f319de511910090fdd2fea8f8a718dd4465b12d98378d757567`  
Company signer SHA256: `a5b2aab2320d02faeb24dd2e3eca28cfd56d5f96dd39d8c03910dcde68d7f783`  
Source revision: `8907921e6ffdcc7a7ce6a01a0e88c3c7a2c2201a`

[Company update feed](https://raw.githubusercontent.com/onpremdev/dispatch-crew-downloads/main/channels/company-pilot.json). Historic 0.1.7/0.1.8 prototype releases are retained for reference.
