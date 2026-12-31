# ReplyMate Android starter — phone-only build path

This is an early Android source project for ReplyMate. It is **not yet a finished universal auto-sender**.

## What currently works in the source
- Native Kotlin + Jetpack Compose interface.
- Text command input and sample New Year draft generation.
- Eight platform draft cards and per-platform selection.
- Approval screen.
- Android Sharesheet handoff. The user still chooses the destination and completes sending.
- A foreground-service shell for future voice activation; **it does not detect "Hey ReplyMate" yet**.

## Build an APK using only your Android phone

You do not need Android Studio on your phone. Build it in GitHub Actions in the cloud.

1. Download and extract the ZIP on your phone (Files app / ZArchiver).
2. In Chrome, open https://github.com and sign in or create an account.
3. Create a new **public or private repository** named `ReplyMate` (do not add a README, license or .gitignore).
4. Upload the *contents* of the extracted `ReplyMate` folder to the repository root. Make sure `.github/workflows/android-apk.yml` is included. If GitHub's mobile upload hides dot-folders, use the browser's **Desktop site** option. The workflow file must exist at `.github/workflows/android-apk.yml`.
5. Open the repository's **Actions** tab. If prompted, enable workflows.
6. Select **Build ReplyMate APK** and tap **Run workflow** (or push to `main`).
7. Wait for the run to finish with a green check.
8. Open the completed run, scroll to **Artifacts**, and download `ReplyMate-debug-apk`.
9. Extract the downloaded artifact ZIP. Tap `app-debug.apk` to install. Android may ask you to allow installs from that browser/file manager.

## Important limitations
- No platform account is connected by this starter.
- The eight entries are draft targets, not live integrations.
- The Sharesheet does not guarantee sending and does not silently send.
- WhatsApp personal group sending, Instagram DMs, Facebook publishing, X, LinkedIn and Gmail require separate supported API/permission work. Telegram and Discord bot integrations send as bots, not as your personal account.
- A real always-listening wake word is not implemented. Android restricts background microphone use; the next milestone needs a tested on-device wake-word engine and explicit microphone/foreground-service opt-in.
- Do not add API keys, passwords, OAuth client secrets or access tokens to source code or GitHub.

## Next development milestones
1. Make the first cloud APK build succeed.
2. Add a real AI drafting backend (keep API keys server-side).
3. Add provider-by-provider OAuth/API integrations where permitted.
4. Add a destination picker and per-action execution receipts.
5. Integrate and test a wake-word engine under Android's microphone rules.
