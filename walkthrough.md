# Security Summary

**Reviewed Files**: 14
**Issues Resolved**: 6

### Issues Resolved
| Area | File | Line | What Was Happening | Impact | Status | How It Was Fixed |
|---|---|---|---|---|---|---|
| Integration Verification Bypass | `server.ts` | 905 | Verification accepted any arbitrary 6-digit code even when it did not match the issued code or session, and `request-access` accepted unverified `instantConfirm` flags. | High | Fixed | Required an active session record with 15-minute expiration, attempt throttling, constant-time code matching, and real Google/GitHub OAuth token validation for instant unlock. |
| Account Overwrite & Auto-Reg | `server.ts` | 2430 | Sign-up activation could overwrite already-activated email accounts, and email sign-in auto-created accounts for unknown email addresses. | High | Fixed | Blocked activation overwrites with HTTP 409, rejected unknown sign-in emails with HTTP 401, and added strict email format checks against header injection. |
| Missing API Key Fallback | `server.ts` | 311 | `authenticateApiKey` silently fell back to the default Live API key when callers omitted an `Authorization` or `X-Nerve-API-Key` header. | High | Fixed | Removed the default-key fallback so missing API keys return HTTP 401, protected `/api/v1/keys/create` and `/api/v1/keys/seal`, and updated all client callers to pass the active key. |
| IPv6 Network Probe Filtering | `server.ts` | 5225 | `isPrivateOrReservedIp` only checked a small subset of IPv6 prefixes, allowing alternate loopback, link-local, and IPv4-mapped loopback forms in outbound probes. | Medium | Fixed | Expanded IPv6 addresses into hextets and blocked unspecified, loopback, IPv4-mapped private ranges, NAT64, unique-local, link-local, and multicast targets. |
| Repository Slug & Path Checks | `server.ts` | 3733 | GitHub, CI, PR diff, and terminal audit handlers checked only `.includes('/')` on repo inputs instead of strict `owner/repo` and branch patterns. | Medium | Fixed | Enforced strict `owner/repo`, branch, and relative file path validation helpers across all GitHub proxy, CI telemetry, diff, and terminal audit endpoints. |
| Firestore Query Quota | `src/firebase.ts` | 429 | `syncAuthenticatedUserAndPeers` queried `github_peers` without a document limit. | Medium | Fixed | Added `limit(100)` to bound peer document reads. |

### Safeguards Verified
| Area | File | How It's Protected |
|---|---|---|
| API Keys & Sealing | `server.ts` & `src/utils/securityEncoding.ts` | Key listings omit plaintext key secrets, sealing is enforced server-side with HMAC digests, and Live/Test keys share synchronized 92-scope parity. |
| Database Security | `firestore.rules` | Enforces owner-scoped read/write rules (`users_public` and `github_peers`) with strict field and type allowlists. |
| Display Board & Integration Sync | `src/components/Integration.tsx` & `src/components/ApiStudioView.tsx` | All 92 scopes, `output_analyzer`, `display_board` (accordion collapse, silent inlet chambers, icon-only Full Display/Copy/Download, `br` split/restore, Rotate), and `integration_sync` endpoints match the live server implementation. |

## PoC Verification

### Integration Gate & Unauthenticated API Key Checks

#### Summary
| Field | Value |
|---|---|
| Issue Type | Broken Authentication & Verification Bypass |
| Impact | High |
| Affected File | `server.ts:311`, `server.ts:905` |
| Test Scenario | Calling protected `/api/v1/keys/list` without a key, sending `instantConfirm: true` without an OAuth token, and submitting wrong 6-digit code `'123456'` to `/api/v1/integration/verify-access`. |

#### How It Was Fixed
Removed the unauthenticated default API key fallback in `authenticateApiKey`, required verified OAuth tokens or valid password hashes for immediate unlock, and enforced constant-time matching against stored 6-digit codes with expiration and retry limits.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Caller requests `GET /api/v1/keys/list` without an API key | Server returns HTTP `401 MISSING_API_KEY` |
| 2 | Attacker sends `{ email, instantConfirm: true }` to `/api/v1/integration/request-access` without an OAuth token | Server rejects request with HTTP `401 OAUTH_VERIFICATION_REQUIRED` |
| 3 | Attacker submits arbitrary `'123456'` to `/api/v1/integration/verify-access` | Server compares constant-time against stored session code and rejects with HTTP `400 INVALID_CONFIRMATION_CODE` |
| 4 | Caller requests `/api/v1/keys/list`, `/api/v1/engine/manifest`, and `/api/v1/engine/call` with a valid Live or Test key | Server returns HTTP `200` with synchronized 92-scope Live/Test parity and latest Display Board metadata |

#### Conclusion
**Fix Verified** — Missing API keys, forged instant-unlock requests, arbitrary 6-digit codes, unknown-email sign-in, repo path traversal, and IPv6 loopback/mapped SSRF probes are all rejected, while all synchronized Live/Test API and UI workflows pass compilation, typechecking, and live endpoint checks.
