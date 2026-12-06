# KeePass2Android fork

## Upstream updates

Preserve the fork's WebDAV fixes from `fix/webdav-preemptive-basic-auth` when syncing `main` with `PhilippC/keepass2android`. Check the merge for overlapping changes to WebDAV authentication, timeouts, transactions, and the Portuguese HTTPS label. For the phone, use the Net artifact from the GitHub Actions run for the merged commit.

## Android signing

Android requires an update to use a signing certificate compatible with the installed APK. The regular `build.yml` workflow currently uses the runner's default Android debug key. Its APKs can have different certificates across runs and must be treated as test builds. A signed APK or its archived artifact supplies the public certificate only. Record and compare certificate fingerprints with `apksigner verify --print-certs` before promising an in-place update.

Use a dedicated persistent keystore for future phone builds, backed up securely outside the repository. Provide it to the signing workflow using GitHub Actions secrets, following the `KEYSTORE_BASE64`, `KEY_STORE_PASSWORD`, and `KEY_PASSWORD` convention in `release.yml` (`kp2a` key alias). Never commit the keystore or its passwords. Keep stable signing restricted to trusted fork workflows and fail the signed build if required secrets are absent. When changing to a new certificate, verify a backup of the KDBX and any key file before replacing the installed app.
