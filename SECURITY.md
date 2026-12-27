# Tonic security

Please report a security issue privately to the maintainer. Use **Security → Report a vulnerability** on the official source repository when available. If there is no private reporting option, request a private contact without posting details publicly.

Include the Tonic version, your Windows version, what happened and the shortest steps that reproduce the problem using sample data. Remove account information, local paths, source URLs, access tokens, cookies and download links. Never attach a profile or the contents of a Tonic data folder.

## Scope

The latest Windows preview is the maintained build. Reports about unsafe extraction, game launching, the Windows bridge, account storage and the update process are especially helpful. Third-party file hosts and accounts are managed by their operators.

## What to expect

* Tonic verifies update metadata with a public key built into the launcher. It checks the installer's length and SHA-256 digest before running it. Updates require user action. This verification is separate from Windows publisher signing.
* Only add download lists you trust. A working download link, automatic extraction or a suggested executable does not certify that a game is safe. Inspect the program before pressing Play.
* Firebase Authentication handles email verification and password recovery. The Windows client stores a protected refresh token for the current user. It keeps the short-lived ID token in memory. Sign out to remove the saved session on this PC.
* Firestore rules in `firebase/firestore.rules` require a verified account to use Friends. Players with a code can look up its display name. Only the two participants can read a friendship or request. Only the recipient can accept it. Never include administrative credentials in the client.
* Private sync starts automatically for verified accounts. You can turn it off per account on each PC. Guests and unverified accounts stay local. Only the owner can read, create or update `accounts/{uid}/sync/profile`. Listing profiles and reading a friend’s profile document are denied. The native client derives the path from its signed-in user, validates the entries and picture and uses a revision check before committing a write. Allow up to 768 KiB for library and Favorites data and 64 KiB for the WebP picture.
* The offline sync cache lives in the Windows user’s WebView storage, separately for each account. Signing out hides that account’s view and keeps pending changes for next time. For a shared PC, sync first, turn off sync on that device and sign out. Use separate Windows accounts to isolate local data.
* Provider tokens and stored paths use Windows data protection for the current user. Other programs running as that user can still access that user's data.
* Keep the release signing key private. Never publish the working directory, local builds, diagnostic captures or account files.
