# DropZone Dev downloads

## DropZone Dev tablet pilot

**Use DropZone Dev for all pre-launch tablet testing.** Dev connects to live Dispatch for authorized crew and schedule testing. There is no separate Company testing lane.

- **Installing for the first time?** [Download the signed DropZone Dev starter APK](https://github.com/onpremdev/dispatch-crew-downloads/releases/download/dev-v0.3.21/dispatch-crew-dev-0.3.21-android.apk). This is [Dev 0.3.21+51](https://github.com/onpremdev/dispatch-crew-downloads/releases/tag/dev-v0.3.21) for Android 9 or later. Open the icon labeled **DropZone Dev**.
- **Seeing build 39?** You opened the old Company app. Install the Dev APK above and open **DropZone Dev**. App updates in the old app do not show Dev releases.
- **Already using DropZone Dev?** Open **App updates** and tap **Check for updates**. You can open it from the sign-in screen. When the app offers a newer build, tap **Install update** and confirm in Android. Use the version shown inside the app, not GitHub's **Latest** badge.

**If sign-in or the first work download fails, check the crew assignment.** Ask Dispatch Admin to verify that your account is enabled and has the Crew role. It must be assigned to the intended active crew in the correct organization. Dispatch can accept your password before your account has a crew assignment.

**If 30-day setup still fails after the crew check, try online-only sign-in.** Clear **Keep crew logged in for 30 days** and sign in while connected. A successful online-only sign-in replaces this tablet's saved offline sign-in setup.

**After Dispatch changes your crew assignment,** sign in again and download work for the new crew.

### Check the tablet against live Dispatch

**Before adding a crew to the live test**, have Dispatch Admin confirm it's eligible for live schedules in Mobile. An active Crew account can sign in and download basic work without a live schedule. For a useful comparison, choose a crew and date with a scheduled visit in Dispatch Calendar. You can install Dev on other tablets while this is being checked.

1. Keep the tablet online. On the sign-in screen, open **Help** and scroll to **HTTPS Dispatch server**. Confirm it is `https://dispatch.onpremservices.com:8443`. If a different address is saved, clear any typed password before replacing the address. Close **Help** and sign in with the local Dispatch username and password assigned to you.
2. In **My Work**, tap **Download work**. Wait for the download to finish without an error. Check the crew name at the top of the screen. If it is wrong or missing, report what the tablet shows before comparing schedules.
3. **If you see Crew Cards**, open it, select **Day**, and tap **Today**. Clear search and filters. Open **Work info**. **Dispatch work checked** must show a time from this test, **Snapshot expires** must be in the future, and **Source** must start with **Verified for this snapshot**. If a check fails, the package is expired, or work is unverified or retained, report **schedule not verified**. A recent contact time does not prove that the schedule source is current.

   **If you only see Today, This week, and All downloaded**, use **Today**. This basic view has no **Work info** in Dev51. Report whether sign-in and download succeeded. Record the crew name and the **Last package** time or revision. Report **schedule not verified**, even if the visible rows match. An empty basic list is not a confirmed zero.
4. In Dispatch, open **Calendar** for the same crew and Eastern date. Compare each dated visit with the tablet. Use Calendar, not the Queue total. One ticket can contain more than one visit. Leave out **Day not set** and closed-ticket history. Reopen any ticket that was open before the download. If either view has unverified schedule coverage, report the visible match or difference as partial. Report a confirmed zero only when both show zero dated visits with verified coverage.

Send the test owner one private result. For each tablet, report installation, sign-in, work download, and Calendar comparison separately. An install alone doesn't confirm live work. Include the tablet label, app build, Eastern test date and time, and the expected and displayed crew. Include the **Source** and **Snapshot expires** values, or **Last package** if you see the basic view. Include both dated-visit counts when available. Say whether the visits matched, differed, or were not verified. If sign-in or download fails, name the step and send the exact on-screen error instead of counts. Do not send passwords, ticket IDs, customer details, or screenshots that show them.

## Company pilot reference

Company build 39 and earlier releases are historical. They do not receive Dev updates. Use **DropZone Dev** above for testing. [Archived Company instructions](https://github.com/onpremdev/dispatch-crew-downloads/blob/e7db9ae11f5b19fecfb7235b8eb36c935fac4e31/README.md#company-pilot-reference).
