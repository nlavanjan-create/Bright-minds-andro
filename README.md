# BRIGHT MINDS Android starter

This is a Kotlin + Jetpack Compose starter project for an Android copy-trading app prototype.

## Current scope
- Dashboard
- Sample trader list
- Demo follow / stop-follow interaction
- My Copies and Profile screens

## Build an APK using a phone (cloud build)
1. Create or sign in to a GitHub account in your phone browser.
2. Create a new repository named `bright-minds-android`.
3. Upload the contents of this ZIP into the repository (not the ZIP file itself), keeping the folder structure.
4. Open the repository's **Actions** tab.
5. Select **Build BRIGHT MINDS APK**, then choose **Run workflow**.
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run, scroll to **Artifacts**, and download `bright-minds-debug-apk`.
8. Extract the downloaded artifact ZIP and install `app-debug.apk` on your Android phone. Android may ask you to allow installation from that browser/files app.

## Important
This is a UI prototype only. It does NOT connect to Exness, MT5, live prices, real traders, deposits, withdrawals, or live orders. All trader profiles and displayed values are sample data.

A production Exness/MT5 integration requires an authorized server-side integration path, broker/provider approval where applicable, secure credential handling, legal/regulatory review, user consent, risk limits, and audit logging. Never put trading passwords or API secrets in the Android app.
