NordVPN Remote 1.0.3 (rootless)

1.0.3 optimizes direct server switching and foreground API stability:
- Send one connect intent without a separate disconnect command.
- Cache public countries for one hour and server lists for 30 seconds.
- Poll every 0.5 seconds and reject confirmation of an old connected session.
- Hide the verified deep-link spinner during API jobs; preserve native lifecycle.
- Bound concurrent HTTP clients to four with a two-second header deadline.
- Guard late work with job identity, deadline and atomic cancellation.
- Enforce separate 60-second connect and 150-second whole-job deadlines.
- Reject malformed catalogs and unsuccessful preference reads.

Local ARM64 build and 877 host policy checks passed. The exact payload was
installed and completed two US switches to Sioux Falls and Wilmington in
2.89 and 1.91 seconds. Request validation, failure recovery, busy gating and
terminal snapshots passed. Health replied in 145 ms with a slow client open.
These are bounded foreground observations, not long-term stability,
uninterrupted traffic or public egress IP guarantees.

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
