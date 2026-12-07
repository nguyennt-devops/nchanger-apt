NordVPN Remote 1.0.4 (rootless)

1.0.4 prioritizes recommendations and preserves native retry/recovery:
- Choose the first eligible fresh recommendation for country and protocol.
- Exclude current and eight recent servers; remove uniform random selection.
- Keep the verified single connect-to-domain path without a preliminary disconnect.
- Do not fail solely because NetworkExtension was disconnected for five seconds.
- Observe connections for up to 120 seconds, with a 210-second whole-job budget.
- Observe the guarded native connection-error view separately from tunnel state.
- Confirm the target for at least one second; report changedServer/connectionOutcome.
- Hold job ownership during failure recovery; return recovery_required when cleanup
  is unconfirmed, instead of accepting overlapping connection attempts.
- Retain bounded concurrent HTTP handling and API-scoped spinner hiding.

ARM64 -Werror build and 907 host checks passed. Rebuilt payload bytes match the
phone-tested binary. SG sg646 and US us14041 target changes were confirmed in
3.76 and 3.26 seconds, including stable confirmation. Earlier controlled failure
injection verified native cancellation and recovery in the preceding build.
Recommendations are not proven identical to private UI ranking. No guarantee of
zero failures, uninterrupted traffic, unique egress IP or long-term stability.

Verified target: NordVPN 9.11.0 build 449, ARM64.
Other app versions fail target guards. Other phones/iOS versions need verification.
Restart only NordVPN after installation. Open the app and keep its UI active.
An authenticated account and existing NordLynx VPN profile are required.
No daemon, background task, API authentication or automatic retries.

GET http://127.0.0.1:47821/health
GET http://127.0.0.1:47821/connect?country=US
GET http://127.0.0.1:47821/status?id=<job-id>

Country metadata is cached for one hour; recommendations are fetched fresh.
Status includes server, city/cityId, changedServer and connectionOutcome.
NetworkExtension connected status must match the selected station.
A new public egress IP is not guaranteed.

On post-acceptance failure, poll through recovering. If failed with
recoveryRequired=true, new connect requests return HTTP 409 recovery_required.
Close/settle the NordVPN error screen and poll status to recheck recovery.
Recovery creates no automatic VPN reconnect attempt.

SECURITY: scoped passcode-only Keychain writes are changed to
AfterFirstUnlockThisDeviceOnly. This reduces protection while locked and
removes the passcode requirement. It is not equivalent to passcode protection.
Removing this package does not migrate or undo items previously stored.
The LocalAuthentication fallback is restricted to the verified app call site.

If an older manual daemon build exists, unload its exact launchd job and
back up/remove its executable/plist before installation (port 47821 conflict).
Source: https://github.com/nguyennt-devops/nchanger-apt
