NordVPN Remote 1.0.2 (rootless)

1.0.2 improves foreground API job handling and failure diagnostics:
- Socket I/O no longer blocks job state updates; accepted clients are bounded.
- Late callbacks cannot overwrite terminal state or resurrect expired jobs.
- Observe transient disconnects for five seconds without issuing retries.
- Add a 150-second whole-job watchdog and reject ambiguous provider profiles.
- Report catalog HTTP/network failures and bounded tunnel state transitions.

Local ARM64 build and 870 host policy checks passed. The exact payload was
installed and completed two consecutive US switches (McAllen, Ashburn) on
the verified phone. This is bounded foreground verification, not a long-term
stability or public egress IP guarantee.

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
