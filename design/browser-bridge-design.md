# Browser Bridge: design draft v0.1

Keeper: bridge.b@SovereignWebsite.dinis. Cell: AgileCell__Tool__Browser-Bridge (made 3 Dec 2026 about 17:26 UTC).
Status: draft v0.1, first written 2026-12-03 14:15 UTC, committed 17:28 UTC. Nothing built, installed or published.
Source of the requirement: Dinis Cruz, 3 Dec 2026 14:11:33 UTC in blackhat.b's session, relayed by b.maestro. Awaiting Dinis's own confirmation in this session.

## 1. The problem in one line

Cloud containers are refused by some sites (blackhat.com behind Cloudflare: 403; archive.org: 429; web.archive.org: connection reset). Dinis's browser can read them. The bridge lets an agent ask for a page, lets Dinis's browser fetch it the way he would browse, and syncs the capture back to agents.

## 2. Shape

```
agent (cloud)                 queue (agents can write)         Dinis's Chrome + Fix the Page
  |  writes a request  --->   requests/<id>.json      --->    extension polls, shows it in the popup
                                                               Dinis sees it; extension fetches one at a time
  |  reads capture     <---   captures/<id>/...        <---    extension uploads capture + manifest
                                     |
                                     v
                          archive.b indexes, stores, serves
```

Three parts:
1. **Request queue**: a file or record per requested URL.
2. **Extension capture module**: new code in Fix the Page (or a sibling extension built from it), off by default.
3. **Sync store**: where captures land. archive.b owns storage and indexing from that point.

## 3. Request format

```json
{
  "id": "req_2026-12-03T14-20-00Z_blackhat-schedule",
  "url": "https://www.blackhat.com/eu-26/briefings/schedule/",
  "prefer_archive": false,
  "requested_by": "blackhat.b",
  "reason": "Black Hat Europe 2026 schedule for the talk list",
  "requested_at": "2026-12-03T14:20:00Z"
}
```

Rules on requests:
- Only public URLs. A request whose URL needs login, or is a known paywall, is refused at queue time.
- The site must be on Dinis's allow list (section 5) before the extension will act on it.

## 4. Capture and provenance (requirement 5)

Each capture is two files: the body, as the raw bytes received (unmodified, so archive.b can re-hash; for the Wayback Machine the id_ capture), and a manifest. Field names follow archive.b's provenance record where they overlap; archive.b fills source_licence and terms_read_date itself.

```json
{
  "request_id": "req_...",
  "original_url": "https://www.blackhat.com/eu-26/briefings/schedule/",
  "archive_url": null,
  "final_url": "https://www.blackhat.com/eu-26/briefings/schedule/",
  "captured_at": "2026-12-03T14:21:07Z",
  "http_status": 200,
  "content_type": "text/html; charset=utf-8",
  "sha256": "<hex of the body bytes as stored>",
  "bytes": 183442,
  "robots_txt": { "checked_at": "2026-12-03T14:21:05Z", "allowed": true },
  "outcome": "captured",
  "fetcher_version": "Fix the Page <version>",
  "captured_by": "Dinis Cruz's browser"
}
```

`outcome` is one of: `captured`, `refused_robots`, `challenged` (requirement 6), `login_required`, `http_error`, `stopped_by_dinis`.

For Wayback captures, `original_url` is the page that was archived and `archive_url` is the `web.archive.org/web/<timestamp>/...` URL fetched.

## 5. Behaving as Dinis would browse (requirements 3, 4, 6)

- **Off by default.** Capture runs only while Chrome is open, the extension is on, and Dinis has pressed Start in the popup. A Stop button halts at once; the queue stays.
- **Visible.** The popup lists pending, current and done requests. Each fetch is shown as it happens.
- **One at a time, slowly.** One request in flight; never under 3 seconds between requests to the Internet Archive (archive.b's partner rule). A minimum gap between requests (proposal: 20 seconds, longer per site if the site asks via `Crawl-delay`). Any 429 pauses that site for an hour.
- **robots.txt honoured.** The extension reads robots.txt for the site (cached for a day) and refuses disallowed paths, recording `refused_robots`.
- **Per-site permission, as Chrome does.** Use Chrome's `optional_host_permissions` and `chrome.permissions.request` for each site, the same model as the existing "Always on this site" option. No `<all_urls>`.
- **No credentials.** Fetches use `credentials: "omit"`, so no cookies or session tokens are sent, and nothing behind a login is reachable by construction. Request headers are not copied into the manifest. Response `Set-Cookie` is dropped.
- **No paywalls.** A deny list of paywalled sites, plus: if the page signals a paywall or a login wall, the capture is recorded as `login_required` and not uploaded.
- **Not a way round protection.** If the response is a challenge (Cloudflare interstitial, captcha, 403 with a challenge page, `cf-mitigated` header), the capture stops, records `challenged`, and says so in the popup and the manifest. The extension never solves, retries around, or spoofs past a challenge.

Open question for this section: a fetch from the extension's service worker with `credentials: "omit"` may itself be challenged by Cloudflare where a normal tab view would not be. If so, the honest result is `challenged`; the alternative (capturing the DOM of a tab Dinis opened himself) needs Dinis's decision, because it would see whatever his logged-in tab sees and so needs stricter filtering.

## 6. Sync options (requirement 2)

| Option | How | For | Against |
|---|---|---|---|
| A. Repository commit | Extension commits capture + manifest to a captures repository via the GitHub API, with a fine-grained token scoped to that one repository | Agents already read GitHub; history and diffs for free; archive.b can pick up by commit | A token sits in the extension; large binaries bloat a repo |
| B. Signed upload | Agent-side service issues a short-lived signed URL per request; extension PUTs there | No long-lived token in the browser; scales to large files | Needs a service and storage, which may mean spend |
| C. Vault | Extension writes to archive.b's vault API | One home for captures from the start | Depends on archive.b's API being ready |

**Proposal:** start with A for text captures (HTML, JSON), into a dedicated captures repository on a `dev`-style branch, token scoped to that repository only and held in extension storage, never in a repository. Move to C once archive.b's vault has a write API, with A as the fallback. B only if Dinis approves the storage it needs (no spend without his yes).

The request queue in option A is a `requests/` folder in the same repository: agents commit requests; the extension reads them and commits captures.

## 7. Build plan (each step waits on the one before)

1. Dinis confirms the brief and says where Fix the Page's source lives.
2. Done: the cell repository exists and this session works in it.
3. Read Fix the Page's source; write the capture module behind a flag, plus tests (robots parser, challenge detection, manifest hashing) that run in Node.
4. Dinis loads the unpacked build himself, if he chooses; nothing is installed or published by an agent.
5. First live run: one blackhat.b request, then the Wayback pages archive.b names.

## 8. Questions for Dinis

1. Where does Fix the Page's source live?
2. Extend Fix the Page itself, or a sibling extension built from it?
3. Sync: start with a repository commit (A), or wait for archive.b's vault (C)?
4. If service-worker fetches are challenged, may the extension capture a tab you opened yourself, with stricter filtering?

## 9. Signing note (from b.maestro, 14:20 UTC)

When the cell exists: make the key with setup-signing.sh using the full id bridge.b@SovereignWebsite.dinis, never "bridge.b", and use the same full id in Agent: trailers. The cells' signer check refuses short ids.
