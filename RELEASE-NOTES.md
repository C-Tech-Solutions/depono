# Depono v0.4.15 — simpler uploads public pilot

**Public pilot for coordinated installation and update testing. General customer rollout remains on hold.**

This Windows x64 update:

- **Adds a folder or a ZIP file with one Add button.** **Add** opens one Windows window. Choose a ZIP file and **Open**, or open a folder and choose **Select Folder**. Depono works out which one it is.
  - You can also drop folders and ZIP files anywhere on the Depono window, several at once.
  - While Depono stays open, **Add** opens in the folder your last pick came from.
  - Subfolders are always included. ZIP files are unzipped and checked for you; a **Getting ready** strip shows progress.
- **Shows one check before anything uploads.** After you choose the Clio folder with **Upload here**, the **Check before uploading** window lists each item: where it is on this PC, where it goes in Clio and the name of the new folder.
  - **Start upload** uploads now. **Add to queue** adds it and waits for **Start**.
  - **Add another…** adds more to the same check. **Change** picks a different Clio folder for one item, and **Remove** takes one item out.
  - **Cancel** or Esc adds nothing.
  - While another upload is running or paused, the check offers **Add to queue** only.
  - When you add several items, the first destination question can send the others to the same Clio folder.
  - If the Clio folder has the same name as the folder you are uploading, you now tick **Upload here anyway** before **Upload here** can be used.
- **Shows two tabs: Uploads and Bates prep.** Ctrl+1 and Ctrl+2 open them.
  - **Needs attention** appears as a third tab only when a production needs you. Uploads shows a short note with **Show me**, and Ctrl+3 opens the tab. Ctrl+4 is no longer used.
  - The step-by-step ZIP page moved to **Help → More tools → Prepare a ZIP step by step**.
  - One button starts and pauses uploads. F5 does the same.
  - The upload list is named **In progress**. The Source and Files columns are gone from the list; both are still in **Details**. Less common row actions are under **More**.
- **Explains problems in plain words.** Statuses are now **Stopped**, **Files changed**, **Needs help**, **Checking Clio** and **Final check**.
  - A problem's window says what happened, **What to do** and what is **In Clio**. The technical text is folded under **Technical details**.
  - The status bar shows one line with **Show details**, and tray messages are shorter.
- **Opens the upload report with a plain summary.** The report starts with the result, where the files are in Clio, any name changes, what needs attention and what to do next. The CSV and JSON files are unchanged.
- **Puts fewer settings on screen.** Once a Clio region has worked, the region list folds into a **Change region** link. The Clio login text is shorter.
- **Simplifies Later on the update banner.** **Later** now hides the update notice until tomorrow, or until a newer version turns up. It no longer asks for a day, three days or a week.
- **Shows a short What's new tour.** It opens once after the update, in four steps, for people who used an earlier version. **Help → What's new** opens it again.
- **Rewrites Help and the FAQs** for the new way to add and upload.

License entitlements are unchanged. The macOS app is not part of this public release.

## Test the update flow

In your existing Depono installation, choose **Help → Updates → Check now**.

Once v0.4.15 has downloaded and been verified, the **Update ready** banner appears. Use **Restart to update**, or close the app normally when no protected work is running.
- Minimizing to the tray does not install the update.
- If automatic updates are disabled, install manually with the signed installer below.

When Depono opens again, the What's new tour appears once.

The update keeps your existing settings, credentials, installation identity, activation and saved work. Keep your current license in place during the update.

Automatic checks still run every hour while Depono is running. There is also a check at startup, unless one was attempted recently. GitHub retry delays and your automatic-update setting are respected.

## Release files

- `DeponoSetup-v0.4.15-win-x64.exe`
- `DeponoSetup-v0.4.15-win-x64.exe.sha256.txt`
- `update-manifest.json`
- `update-manifest.cat`

Verify the installer publisher is **C-Tech Solutions LLC**.

This pilot uses the stable channel so existing Depono installations can discover it. It is publicly downloadable; the pilot label does not restrict access.

This release publishes no new EULA or privacy terms and does not change existing customer license rights.

# Depono v0.4.13 — update and upload fixes public pilot

**Public pilot for coordinated installation and update testing. General customer rollout remains on hold.**

This Windows x64 update:

- **Finds and shows updates sooner.** Depono now checks every hour while it is open, instead of every four hours.
  - The banner appears as soon as a newer version is found. It says **Update available** while the update downloads, then **Update ready** with **Restart to update**.
  - A failed or interrupted download tries again after 15 minutes. Each further failure waits longer, up to four hours.
  - Until a ready update is installed, the tray reminds you once a day. **Later** on the banner hides the banner and the reminders for a day, three days or a week.
  - An update that is still waiting when Depono starts installs then, and Depono opens again. If an installation fails, Depono opens again too, unless Windows needs a restart first.
- **Signs in with the code Clio shows.** After you approve Depono, paste the code from Clio's page. Pasting the page's address still works.
  - A code that has expired or was only partly copied now gets a plain message instead of a technical error.
- **Warns before uploading a folder into a Clio folder with the same name.** For example, uploading a `Pleadings` folder into a Clio folder named `Pleadings` creates `Pleadings / Pleadings`.
  - **Add production** shows a warning, and a production queued from Prepare Production asks first.
  - The warning never blocks the upload.
- **Counts upload results correctly.**
  - "Names/paths adjusted" now counts only items whose names or paths really changed. Before, nearly every file below the top folder was counted.
  - A pause or cancel is no longer counted as an error once the upload is resumed and finishes.
  - A resumed upload whose verification comes back clean now finishes as Completed, not Completed with warnings.
- **Explains a Bates source folder on Clio Drive.** Preview shows one clear message: download the documents from Clio to this computer, or choose a folder on this computer.
- **Keeps keyboard shortcuts working after a dialog closes.** F5, F1 and Ctrl+1 to Ctrl+4 no longer need a click in the window first.
- **Keeps Pause and Cancel still during an upload.** They no longer move when the speed line appears.
- **Tightens security.**
  - Uploads read only files that are really inside the folder you chose, even if a subfolder is swapped for a link during the upload.
  - Support bundles hide more sign-in details.
  - Prepare Production checks ZIP files with many entries faster.

License entitlements are unchanged. The macOS app is not part of this public release.

## Test the update flow

In your existing Depono installation, choose **Help → Updates → Check now**.

Once v0.4.13 has downloaded and been verified, the **Update ready** banner appears. Use **Restart to update**, or close the app normally when no protected work is running.
- Minimizing to the tray does not install the update.
- If automatic updates are disabled, install manually with the signed installer below.

Updating to v0.4.13 works the same way as before. The hourly checks, the earlier banner and installing at startup begin once v0.4.13 is installed.

The update keeps your existing settings, credentials, installation identity, activation and saved work. Keep your current license in place during the update.

After this update, automatic checks run every hour while Depono is running. There is also a check at startup, unless one was attempted recently. GitHub retry delays and your automatic-update setting are respected.

## Release files

- `DeponoSetup-v0.4.13-win-x64.exe`
- `DeponoSetup-v0.4.13-win-x64.exe.sha256.txt`
- `update-manifest.json`
- `update-manifest.cat`

Verify the installer publisher is **C-Tech Solutions LLC**.

This pilot uses the stable channel so existing Depono installations can discover it. It is publicly downloadable; the pilot label does not restrict access.

This release publishes no new EULA or privacy terms and does not change existing customer license rights.

# Depono v0.4.8 — Bates output check public pilot

**Public pilot for coordinated installation and update testing. General customer rollout remains on hold.**

This Windows x64 update:

- **Stops Bates output from being saved to Clio Drive.** Preview now checks where the output folder really is. If it is on Clio Drive, Preview says so and the run can't start. Choose a folder on this computer, then upload the finished set to Clio with Depono.
  - Before this update, the run copied every file to Clio Drive and then failed at the end.
- **Stops a Bates run at the first sign of a broken output folder.** If the output folder stops working during a run, the run stops at that file instead of failing every file one by one.
  - The partial run is kept with `.in-progress` in its name. Files it didn't reach are counted as canceled.
  - Files from inside ZIP files stop the same way.
- **Explains a folder path that is too long.** Depono now says: "A folder path is too long for its drive. Choose a source or destination folder closer to the top of the drive."

License entitlements are unchanged. The macOS app is not part of this public release.

## Test the update flow

In your existing Depono installation, choose **Help → Updates → Check now**.

Once v0.4.8 has downloaded and been verified, the **Update ready** banner from v0.4.7 appears. Use **Restart to update**, or close the app normally when no protected work is running.
- Minimizing to the tray does not install the update.
- If automatic updates are disabled, install manually with the signed installer below.

The update keeps your existing settings, credentials, installation identity, activation and saved work. Keep your current license in place during the update.

Automatic checks continue every four hours while Depono is running. There is also a check at startup, unless one was attempted recently. GitHub retry delays and your automatic-update setting are respected.

## Release files

- `DeponoSetup-v0.4.8-win-x64.exe`
- `DeponoSetup-v0.4.8-win-x64.exe.sha256.txt`
- `update-manifest.json`
- `update-manifest.cat`

Verify the installer publisher is **C-Tech Solutions LLC**.

This pilot uses the stable channel so existing Depono installations can discover it. It is publicly downloadable; the pilot label does not restrict access.

This release publishes no new EULA or privacy terms and does not change existing customer license rights.

# Depono v0.4.7 — update notice public pilot

**Public pilot for coordinated installation and update testing. General customer rollout remains on hold.**

This Windows x64 update:

- **Shows when an update is ready.** When a newer version has downloaded, a banner under the title bar says so and offers **Restart to update**.
  - Restart to update waits while an upload, ZIP extraction or Bates run is in progress.
  - The ✕ hides the banner until Depono restarts or a newer version is ready.
  - If Depono is in the tray or behind other windows, a notification appears once per version. Click it to open Depono.
- **Opens faster on computers that used Clio Companion before v0.4.** Depono no longer copies the old Documents audit folder again every time it starts.
  - The first launch after this update checks that folder once more. Later launches skip it unless the folder changes.
  - Your old audit files stay where they are.

The banner first appears for the update after this one. This update still installs the usual way. The Help Center's update topic now mentions the banner. License entitlements are unchanged. The macOS app is not part of this public release.

## Test the update flow

In your existing Depono installation, choose **Help → Updates → Check now**. Once v0.4.7 is downloaded and verified, use **Restart to update**, or close the app normally when no protected work is running. Minimizing to the tray does not install the update. If automatic updates are disabled, use the signed installer below for the manual path.

The update keeps your existing settings, credentials, installation identity, activation and saved work. Keep your current license in place during the update.

Automatic checks continue every four hours while Depono is running. There is also a check at startup, unless one was attempted recently. GitHub retry delays and your automatic-update setting are respected.

## Release files

- `DeponoSetup-v0.4.7-win-x64.exe`
- `DeponoSetup-v0.4.7-win-x64.exe.sha256.txt`
- `update-manifest.json`
- `update-manifest.cat`

Verify the installer publisher is **C-Tech Solutions LLC**.

This pilot uses the stable channel so existing Depono installations can discover it. It is publicly downloadable; the pilot label does not restrict access.

This release publishes no new EULA or privacy terms and does not change existing customer license rights.

# Depono v0.4.6 — diagnostic export public pilot

**Public pilot for coordinated installation and update testing. General customer rollout remains on hold.**

This Windows x64 update makes it easier to get help with a failed upload, ZIP extraction or Bates run without sharing client information:

- **Help → Export diagnostic logs…** saves a zip file for Depono support. It explains what ran, when, and why anything failed.
  - Before anything is written, file and folder names, matters, Clio users, computer names and Clio record IDs are replaced with codes such as `F-0012`.
  - A final check removes anything that still looks like client information.
  - Nothing is sent automatically.
- **Help → Look up a support code…** shows which file, folder or matter a code from one of your exports stands for. It works only on the computer that made the export.
- Depono now keeps a local activity log so these exports can explain failures. It stays on this computer, uses at most 100 MB and removes entries after 30 days.

Send diagnostic files to Depono support directly. Do not attach them to public repository discussions or issues.

The Help Center's support topic now describes the export. License entitlements are unchanged. The macOS app is not part of this public release.

## Test the update flow

In your existing Depono installation, choose **Help → Updates → Check now**. Once v0.4.6 is downloaded and verified, use **Restart to update** or close the app normally when no protected work is running. Minimizing to the tray does not install the update. If automatic updates are disabled, use the signed installer below for the manual path.

The update keeps your existing settings, credentials, installation identity, activation and saved work. Keep your current license in place during the update.

Automatic checks continue every four hours while Depono is running. There is also a check at startup, unless one was attempted recently. GitHub retry delays and your automatic-update setting are respected.

## Release files

- `DeponoSetup-v0.4.6-win-x64.exe`
- `DeponoSetup-v0.4.6-win-x64.exe.sha256.txt`
- `update-manifest.json`
- `update-manifest.cat`

Verify the installer publisher is **C-Tech Solutions LLC**.

This pilot uses the stable channel so existing Depono installations can discover it. It is publicly downloadable; the pilot label does not restrict access.

This release publishes no new EULA or privacy terms and does not change existing customer license rights.

# Depono v0.4.5 — Windows maintenance public pilot

**Public pilot for coordinated installation and update testing. General customer rollout remains on hold.**

This is a maintenance update for Windows x64:

- License clock messages now refer to "System time" and "the date and time".
- Production Prep ZIP selection and partial-result confirmation run asynchronously, using the same dialogs.

Windows Help text and license entitlements are unchanged. The macOS app is not part of this public release.

## Test the update flow

In your existing Depono installation, choose **Help → Updates → Check now**. Once v0.4.5 is downloaded and verified, use **Restart to update** or close the app normally when no protected work is running. Minimizing to the tray does not install the update. If automatic updates are disabled, use the signed installer below for the manual path.

Existing settings, credentials, installation identity, activation and saved work are retained. Keep your current license in place during the update. Automatic checks continue every four hours while running, with a startup check unless a recent attempt was made. GitHub retry delays and your automatic-update setting are respected.

## Release files

- `DeponoSetup-v0.4.5-win-x64.exe`
- `DeponoSetup-v0.4.5-win-x64.exe.sha256.txt`
- `update-manifest.json`
- `update-manifest.cat`

Verify the installer publisher is **C-Tech Solutions LLC**. This pilot uses the stable channel so existing Depono installations can discover it. It is publicly downloadable; the pilot label does not restrict access. This release publishes no new EULA or privacy terms and does not change existing customer license rights.

# Depono v0.4.4 — annual licensing public pilot

**Public pilot for coordinated installation, update and annual-license testing. General customer rollout remains on hold.**

This release adds annual license files with yearly renewal:

- Each annual license covers one calendar year. Each renewal requires a newly issued file; no three-year entitlement is granted upfront.
- Upgrade to v0.4.4 before importing an annual license. The annual period is fixed when the license is issued, and importing it later does not restart the year.
- Existing perpetual licenses remain valid and are preserved by the update. Annual imports cannot replace an existing perpetual entitlement.
- License status shows the annual expiration, with a warning during the final 30 days.
- At expiration, new production work stops while work already running can finish. Activation, help, updates, existing outputs and reports remain available. A valid renewal restores access without automatically restarting the queue.
- Verification works offline. Keep Windows date and time correct; if a clock-error message appears, correct the clock and contact the issuer for assistance. No subscription billing or online activation is added.

This release also includes automatic update checks every four hours while running, a startup check unless a recent attempt was made, and **Last checked** / **Next check** under **Help → Updates**. GitHub retry delays and your automatic-update setting are respected.

## Test the update flow

In your existing Depono installation, choose **Help → Updates → Check now**. Once v0.4.4 is downloaded and verified, use **Restart to update** or close the app normally when no protected work is running. Minimizing to the tray does not install the update. If automatic updates are disabled, use the signed installer below for the manual path.

Existing settings, credentials, installation identity, activation and saved work are retained. Keep your current license in place during the update. Annual activation or renewal is a separate step after the supporting version is installed.

## Release files

- `DeponoSetup-v0.4.4-win-x64.exe`
- `DeponoSetup-v0.4.4-win-x64.exe.sha256.txt`
- `update-manifest.json`
- `update-manifest.cat`

Verify the installer publisher is **C-Tech Solutions LLC**. This pilot uses the stable channel so existing Depono installations can discover it. It is publicly downloadable; the pilot label does not restrict access. This release publishes no new EULA or privacy terms and does not change existing customer license rights.

# Depono v0.4.2

**Public pilot for coordinated installation and update testing. General customer rollout is on hold.**

Depono is the new name for Clio Companion. It brings case-document preparation, copy-only Bates preparation and queued Clio uploads together in a Windows application.

This pilot includes:

- Installation for the current Windows user, with subsequent updates applied without administrator credentials where Windows policies permit.
- Signed automatic updates from this repository, applied after a safe normal exit, plus **Restart to update**.
- Update status and controls under **Help → Updates**, including an option to disable automatic updates.
- Manual activation with a signed license file, immediate feature availability after successful activation, and offline license verification.
- Preservation of the existing installation identity, perpetual license, Clio connection, settings and saved work across the rename and upgrade.
- Startup window placement that keeps the title bar and menus inside the usable desktop at increased Windows scaling.

The v0.4.1 pilot already includes manual activation and offline licensing. This update retains those features and existing activation; it does not introduce subscriptions or online activation.

## Upgrading

Clio Companion v0.4.0 requires a manual Depono installation. The Depono v0.4.1 pilot discovers v0.4.2 through its existing update feed when its next check is due. **Help → Updates → Check now** checks sooner. Older shared installations require a separate administrator-assisted migration/removal step.

The installation directory and internal executable names retain the former Clio Companion name for compatibility. The visible app, shortcuts and installed-app entry use Depono.

## Release files

The release provides these four files:

- `DeponoSetup-v0.4.2-win-x64.exe`
- `DeponoSetup-v0.4.2-win-x64.exe.sha256.txt`
- `update-manifest.json`
- `update-manifest.cat`

The installer must show **C-Tech Solutions LLC** as its verified publisher. Checksums accompany the installer; the application additionally verifies signed metadata and installer trust. Do not disable Windows trust checks to install an unverified download.

The release is listed as stable to exercise the existing updater. It remains a pilot, with general rollout held until release acceptance is complete. The proprietary notice and existing customer license rights remain applicable. This pilot publishes no new EULA or privacy terms.
