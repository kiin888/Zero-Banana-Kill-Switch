# Zero Banana remote access

Upload `kill-switch.json` to the root of the public repository
https://github.com/KoxKax/Zero-Banana-Kill-Switch on branch `main`.

The extension reads:
https://raw.githubusercontent.com/KoxKax/Zero-Banana-Kill-Switch/main/kill-switch.json

Keep `schemaVersion` equal to `1`. Set `enabled` to `false` and commit to
revoke access for all installations containing this feature. Set it to `true`
and commit to restore access. `message` is plain text shown when access is revoked.
No GitHub token is included in the extension. This endpoint returns data only;
the extension never downloads or executes remote JavaScript.

The service worker checks at startup, before processing when the cached check
is older than five minutes, and through a five-minute Chrome alarm. Browser
sleep, connectivity and GitHub caching can delay delivery. Opening the popup
also checks access using the same cache. A successful enabled policy permits
up to 24 hours offline from the last successful check; a recorded revocation
stays locked even offline until a valid enabled policy is fetched.

First use with no successful check is locked, including when the JSON is
missing, private, invalid, or unreachable. Do not distribute this build until
the public raw URL serves the provided JSON successfully.

The popup displays the locked status. Online image processing and replacement
downloads are blocked, and the packaged image/video studios verify access
before processing and before exposing newly processed results. Pending owned
downloads are cancelled when revocation is received. A running video export
may finish computing, but its newly generated result is not exposed after a
failed access recheck. Existing saved files and previously displayed results
cannot be recalled. The standalone web build has no extension runtime and is
outside this extension access policy.

This is a global availability switch, not a per-user license system or
tamper-proof DRM. Older versions without this feature cannot be revoked with
this file, and a person who modifies the local code can remove client checks.
Changing only this JSON cannot erase user files or uninstall an extension.
