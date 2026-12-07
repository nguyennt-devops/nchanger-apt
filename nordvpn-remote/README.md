NordVPN Remote 1.0.1 (rootless)

1.0.1 fixes missing parent directory entries in the Debian data archive.
The tweak binary is unchanged from 1.0.0.

Verified target: NordVPN 9.11.0 build 449, ARM64.
Other app versions fail target guards. Other phones/iOS versions need verification.
Restart only NordVPN after installation. Open the app and keep its UI active.
An authenticated account and existing NordLynx VPN profile are required.
No daemon, background task, API authentication or automatic retries.

GET http://127.0.0.1:47821/health
GET http://127.0.0.1:47821/connect?country=US
GET http://127.0.0.1:47821/status?id=<job-id>

The API picks a catalog city uniformly, then a server in that city.
Status includes city/cityId. NetworkExtension connected status must match
the selected station. A new public egress IP is not guaranteed.

SECURITY: scoped passcode-only Keychain writes are changed to
AfterFirstUnlockThisDeviceOnly. This reduces protection while locked and
removes the passcode requirement. It is not equivalent to passcode protection.
Removing this package does not migrate or undo items previously stored.
The LocalAuthentication fallback is restricted to the verified app call site.

If an older manual daemon build exists, unload its exact launchd job and
back up/remove its executable/plist before installation (port 47821 conflict).
Source: https://github.com/nguyennt-devops/nchanger-apt
