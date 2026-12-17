# Security hardening — December 2026

## src/Viewer.php authorization

`src/Viewer.php` is listed in `no-auth-pages`. Access is meant to be limited to the WebAuth user named in
the `approved-users` / `approved-users-2` project settings. Changes:

* `SSNMasker::parseApprovedUsers()` turns each textarea setting into a trimmed list and drops empty
  entries. An empty setting is now `[]`, not `[""]`.
* `SSNMasker::checkIfAuthorizedUser()` denies an empty or missing WebAuth user and compares with strict
  `in_array(..., true)`.
* All values echoed by the page are HTML-escaped.

### Behaviour change

With `approved-users-2` empty, a wipe by a group-1 user now takes effect immediately (single-group
workflow), as the `count($approved_users_2) > 0` check intended. Before, the empty setting counted as one
entry and the wipe waited for a group 2 that did not exist.

### Verification (local, 2026-12-17)

Throwaway project with a fake record, `approved-users` set and `approved-users-2` empty:

| Case | Before | After |
|---|---|---|
| POST `submit=VIEW` with no WebAuth user | SSN shown | "You do not have access" |
| POST `submit=WIPE` with no WebAuth user | wipe path reachable | "You do not have access", value unchanged |
| Approved WebAuth user, `submit=VIEW` | SSN shown | SSN shown |
| WebAuth user not in either list | denied | denied |
