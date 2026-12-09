# DropZone Dev 2 downloads

## Install or update a test tablet

**Use DropZone Dev 2 for pre-launch tablet testing.** On Android 9 or later, [download the signed Dev 2 starter APK, 0.3.26+56](https://github.com/onpremdev/dispatch-crew-downloads/releases/download/dev2-v0.3.26/dispatch-crew-dev2-0.3.26-android.apk). Open the file to install, then open the icon labeled **DropZone Dev 2**.

- **Seeing build 39, build 51, or the old DropZone or DropZone Dev icon?** Install Dev 2 from the link above. It installs alongside the old apps. Do not uninstall them or clear their data. They keep their own drafts and photos and cannot receive a Dev 2 update.
- **Already using DropZone Dev 2?** Open **App updates** and tap **Check for updates**. The channel should be **dev-pilot-v2**. When a newer build is ready, tap **Install update** and confirm in Android. If prompted, allow installs from **DropZone Dev 2**, return to the app, and tap **Install update** again. Use the build number shown in the app, not GitHub's **Latest** badge.

## Check sign-in, crew, and today's work

Before a live test, ask Dispatch Admin to confirm your account is enabled and assigned to the intended active crew in the correct organization. An active Crew account can download basic work even if live schedules are not enabled for that crew. To compare schedules, choose a crew and date with a scheduled visit in Dispatch Calendar.

1. Keep the tablet online. On the sign-in screen, open **Help** and scroll to **HTTPS Dispatch server**. Confirm it is `https://dispatch.onpremservices.com:8443`. If a different address is saved, clear any typed password before changing the address. Close **Help** and sign in with your assigned local Dispatch account.
2. In **My Work**, tap **Download work**. Wait for the download to finish without an error. Check the crew name shown at the top. If it is wrong or missing, report what the tablet shows before comparing schedules. If Dispatch changed your assignment, sign in again and download work for the new crew.
3. If you see **Crew Cards**, open it and select **Day** and **Today**. Clear search and filters. Open **Work info**. Check that **Dispatch work checked** is from this test, **Snapshot expires** is in the future, and **Source** says **Verified for this snapshot**. That label describes the download. It does not replace the Calendar comparison.

   If you see **Today**, **This week**, and **All downloaded** instead, select **Today** and open **Work info**. Record the crew, **Source**, and **Last package**. A basic list can confirm that work downloaded, but its job count does not verify the live schedule. If the source is unverified, retained, expired, or unknown, report **schedule not verified**, even if the visible rows match.

4. In Dispatch, open **Calendar** for the same crew and Eastern date. Compare the dated visits, not the Queue total. One ticket can have more than one visit. Leave out **Day not set** and closed-ticket history. Reopen any ticket that was open before the download. If either side has unverified coverage, report the visible match or difference as partial. Report a confirmed zero only if both sides show zero dated visits with verified coverage.

If sign-in or the first download fails, ask Dispatch Admin to verify the Crew role and assignment. Dispatch can accept a password before the account has a crew assignment. If the assignment is correct but 30-day setup still fails, clear **Keep crew logged in for 30 days** and sign in while connected. A successful online-only sign-in replaces the saved offline sign-in setup in this app.

Send the test owner a private result. List installation, sign-in, work download, and Calendar comparison separately. Include the tablet label, installed build, Eastern time, and the expected and displayed crew. Include **Source**, **Snapshot expires**, and each dated-visit count if available. If sign-in or download failed, name the step and report the exact on-screen error instead of counts. Do not send passwords, ticket IDs, or customer details.

## Company pilot reference

Company build 39 and the original Dev build 51 are historical. Neither receives Dev 2 updates. Their downloads remain available. [Archived Company instructions](https://github.com/onpremdev/dispatch-crew-downloads/blob/e7db9ae11f5b19fecfb7235b8eb36c935fac4e31/README.md#company-pilot-reference) · [Original Dev 51 release](https://github.com/onpremdev/dispatch-crew-downloads/releases/tag/dev-v0.3.21).
