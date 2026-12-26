# animepahe-cxx — build plan

A single-binary CLI that carries a browser's TLS fingerprint, replays a `cf_clearance`
cookie, resolves the HLS playlist itself, and writes an mp4. No Node, no Python, no shell
pipeline.

Protocol facts below were verified against animepahe.pw on 2026-12-26.

## 1. Is C++ the right call

Yes. The thing that would have sunk it — hand-rolling a TLS stack that handshakes like
Chrome — is a solved dependency.

curl-impersonate publishes `libcurl-impersonate` as a release artifact alongside its CLI: a
static `.a`, a shared `.so`, and a full `include/curl/` tree. It is a drop-in libcurl with
one extra option, `CURLOPT_IMPERSONATE` (string, option 999), plus fine-grained controls for
TLS extension order, HTTP/2 SETTINGS, ALPS, GREASE and signature algorithms. Prebuilt for
`x86_64-linux-gnu`, `aarch64-linux-gnu`, musl variants, `arm64-macos`, `x86_64-macos`,
`arm64-win32`, `i686-win32`, iOS and Android.

This is the same engine Python's `curl_cffi` wraps. C++ does not mean reimplementing the
hard part — it means linking the same library without an interpreter in front of it.

### What C++ actually costs

One real thing: Python's `yt-dlp` hands you the entire HLS downloader for free. In C++ you
write it (section 7). A few hundred lines of well-understood work, not research.

| Concern | C++ + libcurl-impersonate | Python + curl_cffi |
| --- | --- | --- |
| Browser TLS fingerprint | prebuilt, one setopt | prebuilt, `curl_cffi` 0.17.1 |
| HLS download + remux | you write it (~300–500 lines + ffmpeg) | free via yt-dlp |
| AES-128 segment decryption | free — BoringSSL already linked | free via yt-dlp |
| Ship as one file | native static link, no runtime | PyInstaller bundles an interpreter |
| Artifact size | ~8–15 MB stripped | ~30–60 MB bundled |
| Time to first working download | 1–3 weekends | 1 evening |

**Correct one expectation:** "lightweight standalone" lands at ~8–15 MB stripped, not a few
hundred KB. The static archive is 64 MB before the linker drops unused objects, because
BoringSSL, brotli, zstd, nghttp2, nghttp3 and c-ares come along. Still one self-contained
file with no runtime — which is the property you wanted — but size is not where this wins.

**Before writing C++:** spike section 6 (unpacking the player page) in ~30 minutes of
Python. It is the one unsolved step in the whole flow and exactly where the existing bash
tool is broken. Everything else here is proven. Do not discover it is hard after building a
C++ skeleton around it.

## 2. What is already proven

| Finding | Evidence |
| --- | --- |
| A pasted browser cookie works from a non-browser client | Chrome `cf_clearance` + `--impersonate chrome154` returned live JSON |
| The handshake must match the user-agent | Plain curl sends JA4 `t13d2713h2_b4f9224df7c1_…` / UA `curl/8.23.0-IMPERSONATE` → 403 everywhere. With a target: `t13d1517h2_8daaf6152771_…` → works |
| A near-version profile is close enough | Chrome 159's cookie accepted under `chrome154`, `chrome152`, `chrome151` |
| A headless anti-detect browser is the wrong cookie source | Camoucat's Firefox 159 beta clearances refused under `firefox160` and `firefox155` |
| Episode numbers are not 1-based | A 12-episode split-cour listing numbered 12–23. Read `.episode`, never assume `1..n` |
| The player page still uses the classic packer | 14,547-byte page, one `<script>eval` line, 3,435 chars of packed payload |

## 3. Request pipeline

| Stage | Request | Status |
| --- | --- | --- |
| S1 Resolve title → slug | `GET /api?m=search&q={title}` | proven |
| S2 List episodes | `GET /api?m=release&id={slug}&sort=episode_asc&page={n}` | proven |
| S3 Fetch play page | `GET /play/{slug}/{episode session}` | proven |
| S4 Fetch mirror player page | `GET https://kwik.cx/e/{id}` + `Referer: https://animepahe.pw/` | proven |
| S5 Unpack script → m3u8 URL | pure computation | **open problem** |
| S6 Download HLS → mp4 | `GET {m3u8}` → segments → remux, Referer from the mirror's origin | new work |

- **S1** candidates each carry a `session` UUID acting as the slug. Slugs change over time;
  never cache them as permanent identifiers. Skipped entirely when the user supplies a slug
  or a URL.
- **S2** is paginated — read `last_page`, walk every page, concatenate `data[]`.
- **S3** returns one `<button>` per mirror with `data-src`, `data-resolution`, `data-audio`,
  `data-av1`. Filter `data-av1="0"`, then select by resolution and audio. ~5 mirrors typical.
- **S4** needs the Referer but no clearance cookie — different host.

## 4. Protocol reference

### Request invariants (main host)

| Element | Value | Why |
| --- | --- | --- |
| Impersonation target | `CURLOPT_IMPERSONATE` = `"chrome154"` | Sets TLS + HTTP/2 fingerprint |
| Cookie | `cf_clearance={value}` | Proof of solved challenge; expires within the hour |
| User-agent | Exact UA from the browser that produced the cookie | Cross-checked against the handshake |
| Accept-Encoding | Let the profile set it | Overriding breaks the fingerprint |
| Base host | Read from the stored site profile — never a compile-time constant | The site changes domain regularly |

The cookie is bound to the **public IP** that solved the challenge. A binary on a seedbox or
in CI cannot use a cookie pasted from a laptop browser. Treat clearance as per-machine state.

### The host is not a constant

The site moves domain often enough that hardcoding one guarantees the tool breaks. Hardcoding
is also what the bash predecessor does, in four places. Two rules follow.

**The host is state, stored with the cookie that belongs to it.** A `cf_clearance` is issued
per-domain: when the site moves, an existing cookie is dead no matter what, because the
challenge has to be solved again on the new domain. Host, cookie and user-agent are therefore
one record — a *site profile* — not three loose settings.

That makes `auth` the natural place to follow a move. Getting a cookie already requires
opening the site in a browser, and at that moment the current domain is on screen:

```bash
animepahe auth --url https://<current-domain>/
```

The step you cannot avoid is the step that updates the domain. **Do not build
auto-discovery** — redirect-chasing, a hosted domain list, DNS probing. All of it is fragile,
becomes its own maintenance surface, and buys nothing over a flag set during a step that is
already mandatory.

**Accept a URL anywhere a slug is accepted**, and take the host from it. Parse all of these
into `{host, slug, episode session?}`:

| Input | Yields |
| --- | --- |
| `ec523bff-e01b-4de4-22b2-597d237656f2` | slug only — host comes from the stored profile |
| `https://<host>/anime/<slug>` | host + slug |
| `https://<host>/play/<slug>/<session>` | host + slug + **one specific episode**, no listing needed |
| `<host>/anime/<slug>` | same, scheme defaulted to https |

Normalize on the way in: lowercase the host, strip a trailing slash, default the scheme, and
validate the slug's shape before it reaches a request.

> **Security — do not skip this.** Never attach the stored cookie to an arbitrary host a URL
> happens to name. A crafted URL would otherwise exfiltrate the user's clearance to any
> server. Bind each cookie to its issuing host, and when a parsed URL names a different one,
> refuse the request and say the profile needs re-authing for that domain.

### The mirror host moves independently

The mirror is a different service on a different domain, and it changes on its own schedule.
The URL itself is already dynamic — it comes from `data-src` in the play page — but **the
Referer for segment fetches must be derived from that URL's own origin**, never a constant.
This is a live bug in the bash tool: it parses the mirror URL dynamically, then passes a
hardcoded `https://kwik.cx/` as the referer. The parsed URL follows a move; the referer does
not.

### Response shape

```jsonc
// GET /api?m=release&id=…&sort=episode_asc&page=1
{
  "total": 12, "per_page": 30, "current_page": 1, "last_page": 1,
  "data": [
    { "id": 51168, "anime_id": 4512,
      "episode": 12,            // display number — may not start at 1
      "session": "281d0a99…",   // used to build the /play/ URL
      "created_at": "…" }
  ]
}
```

On challenge the body is HTML starting `<!DOCTYPE html>` titled `Just a moment...`. Raise a
typed "clearance rejected" error, not a JSON parse failure.

## 5. The TLS fingerprint layer

```cpp
#include <curl/curl.h>

CURL* h = curl_easy_init();
curl_easy_setopt(h, CURLOPT_IMPERSONATE, "chrome154");   // the whole trick
curl_easy_setopt(h, CURLOPT_URL, url.c_str());
curl_easy_setopt(h, CURLOPT_USERAGENT, cfg.user_agent.c_str());
curl_easy_setopt(h, CURLOPT_COOKIE, ("cf_clearance=" + cfg.cf_clearance).c_str());
curl_easy_setopt(h, CURLOPT_ACCEPT_ENCODING, "");        // let the profile decide
curl_easy_setopt(h, CURLOPT_FOLLOWLOCATION, 1L);
curl_easy_setopt(h, CURLOPT_WRITEFUNCTION, &append_to_string);
curl_easy_setopt(h, CURLOPT_WRITEDATA, &body);
CURLcode rc = curl_easy_perform(h);
```

Set `CURLOPT_IMPERSONATE` **before** other TLS options — it presets a batch of them and
later calls win.

Design notes:

- One `HttpClient` constructed from a `Profile{target, ua, cookie}`. Nothing else in the
  codebase includes `curl.h`.
- Return `Response{long status; std::string body; Headers headers;}` plus a separate
  `ChallengeDetected` error when the body smells like an interstitial — guard in one place.
- Reuse one handle per host; a fresh handshake per segment is wasteful across hundreds.
- Make the target runtime-configurable. It must track whatever Chrome the user pasted from.
- **Verify the fingerprint in a test** against a JA4-echo service, asserting the hash changes
  with the target. This catches a mislinked system libcurl silently replacing the
  impersonating one — the most likely build-level bug in the project.

## 6. Unpacking the player page

The playlist URL sits inside a script packed with the classic Dean Edwards packer:

```js
eval(function(p,a,c,k,e,d){
  while(c--) if(k[c]) p = p.replace(new RegExp('\\b'+e(c)+'\\b','g'), k[c]);
  return p
}('<payload>', <base>, <count>, '<tok>|<tok>|…'.split('|'), 0, {}))
```

Unpacking is a pure string transform, no JS engine required:

1. Parse the four trailing arguments: payload `p`, radix `a`, count `c`, `|`-delimited token
   table `k`.
2. For `i` from `c-1` down to `0`, where `k[i]` is non-empty, replace whole-word occurrences
   of `encode(i)` with `k[i]`.
3. `encode(n)` is base-`a` with a quirk: digits above 35 map to `char(n + 29)` rather than
   continuing the alphabet. Reproduce exactly.
4. Search the result for the playlist assignment, take the URL through `.m3u8`.

**Verify, do not assume.** Mirror hosts have historically shipped custom `e()`
implementations and extra wrapper layers. Read the real `e()` off the live page during the
spike. If it has diverged, fall back to embedding QuickJS (~1 MB, one C file, evaluates with
no DOM). Budget for that possibility; do not plan for it.

**Why not keep the sandbox approach:** the bash tool POSTs the packed script to a
third-party code-execution service and greps the response. That stage is what currently
fails. It puts a free external service on the critical path of every episode, leaks the
payload to a third party, and fails indistinguishably from the site changing.

**Guard against silent breakage:** treat "unpacked but found no `.m3u8`" as a distinct, loud
error from "could not unpack". The first means the player changed; the second means the
obfuscation changed. Conflating them is what makes the current tool's single
`Missing video list!` warning so hard to act on.

## 7. HLS download and remux

**Playlist parsing.** Expect a media playlist, not a master. Handle `#EXTINF`,
`#EXT-X-KEY`, `#EXT-X-MEDIA-SEQUENCE`, `#EXT-X-ENDLIST`; ignore the rest. Resolve relative
segment URIs against the playlist URL.

**Segment fetch.**

- `curl_multi` with a fixed window of 4–8 concurrent segments.
- A Referer on every segment request, **derived from the mirror URL's origin** — not a
  hardcoded host. Segment servers check it. The bash tool passes a constant
  `https://kwik.cx/` to yt-dlp, which silently stops matching the moment the mirror moves.
- Keep the impersonation profile on segment requests; do not drop to plain curl.
- Write `{output}.partN` and assemble on completion so an interrupted run resumes. Retry
  each segment 3× with backoff before failing the episode.
- Report progress by segments completed, not bytes — total size is unknown until the end.

**Decryption.** On `#EXT-X-KEY:METHOD=AES-128`, fetch the key URI once, cache it, decrypt
each segment with AES-128-CBC. IV is the explicit `IV=` attribute, or the media sequence
number as a 16-byte big-endian integer when absent. BoringSSL is already linked via
libcurl-impersonate — link its EVP interface deliberately rather than relying on transitive
symbols.

**Container.** Concatenated MPEG-TS is already playable, so the honest minimum is to write
`.ts`. For mp4, shell out to `ffmpeg -c copy` — stream copy, no re-encode, a second or two
per episode. Writing an mp4 muxer would be the worst use of effort in this plan. Detect
ffmpeg at startup, name it clearly if absent, degrade to `.ts` rather than failing.

## 8. The site profile

Host, cookie and user-agent are one record with one lifetime. No amount of C++ removes the
need for a real browser to solve the challenge once.

Store the three together, because they expire together: a cookie is only valid for the domain
that issued it and the user-agent that requested it. Splitting them into independent settings
invites the state where two of three are current.

```cpp
// config/SiteProfile.h
struct SiteProfile {
  std::string host;          // "animepahe.pw" — no scheme, no trailing slash
  std::string cf_clearance;  // valid only for `host`
  std::string user_agent;    // the UA that solved the challenge
  std::string target;        // impersonation profile, e.g. "chrome154"
};
```

| Source | Effort | Verdict |
| --- | --- | --- |
| Paste from browser via `auth --url`, which takes the current domain, prompts for cookie + UA, validates with one live request, stores all three | Low | **Build this.** Proven to work |
| Read Chrome's cookie store directly (SQLite + DPAPI / keyring) | Medium, platform-specific ×3 | Maybe later. Nice ergonomics, real maintenance burden |
| Drive a headless browser | High | **Do not.** Already disproven here, and reintroduces the 1.3 GB runtime the single binary exists to avoid |

Store state in the platform config directory (`%APPDATA%`, `$XDG_CONFIG_HOME`,
`~/Library/Application Support`), not beside the binary. The cookie is a credential: create
0600, never log it, redact from verbose output.

**Expiry is the common failure.** When a request returns a challenge, exit with a distinct
code and a message saying to re-run `auth`. This single affordance is the difference between
a tool that feels broken and one that feels maintained.

## 9. CLI surface

```bash
# one-time, and again whenever the site moves domain or the cookie expires
animepahe auth --url https://<current-domain>/

animepahe search "jobless reincarnation"

# every anime argument takes a slug OR a full URL, interchangeably
animepahe episodes ec523bff-e01b-4de4-22b2-597d237656f2
animepahe episodes https://<host>/anime/ec523bff-e01b-4de4-22b2-597d237656f2

# a /play/ URL names one episode outright — no listing, no --episode
animepahe get https://<host>/play/<slug>/<session>

animepahe url <slug> --episode 12   # resolve without downloading
animepahe get <slug> --episode 12-23 --resolution 720 --audio jpn \
                     --out ~/anime --jobs 4
```

| Flag | Behaviour |
| --- | --- |
| `--episode` | `12`, `12,15`, `12-23`, `all`. Resolve against real numbers; **fail loudly** on a number that does not exist |
| `--resolution` | Preferred height; fall back to highest and say so on stderr |
| `--audio` | Language code from `data-audio`; falls back with a notice |
| `--out` | Output directory. Default: cwd, *not* the binary's location — the original's biggest wart |
| `--jobs` | Concurrent segment fetches, default 4 |
| `--target` | Override the impersonation profile |
| `--host` | Override the stored host for one invocation. A host that does not match the stored cookie's domain is refused, not silently used |
| `--json` | Machine-readable `search` / `episodes` output |

Exit codes: `0` success, `2` usage, `3` clearance rejected/expired, `4` extraction failed,
`5` download incomplete.

## 10. Build and distribution

| Library | Role | How |
| --- | --- | --- |
| `libcurl-impersonate` | All HTTP, plus BoringSSL for AES | Download per-platform release archive in CMake; do not build from source |
| `nlohmann/json` | API responses | Single header, `FetchContent` |
| `CLI11` | Argument parsing | Single header, `FetchContent` |
| ffmpeg | TS → mp4 stream copy | Runtime dependency, detected not bundled |
| QuickJS | Fallback script evaluation | Only if the native unpacker proves insufficient |

```cmake
# cmake/CurlImpersonate.cmake — sketch
set(CI_VERSION 2.5.0)
#   libcurl-impersonate-v${CI_VERSION}.${CI_TRIPLE}.tar.gz
#   triples: x86_64-linux-gnu | aarch64-linux-gnu | x86_64-linux-musl
#            arm64-macos | x86_64-macos | arm64-win32 | i686-win32
add_library(curl::impersonate STATIC IMPORTED)
set_target_properties(curl::impersonate PROPERTIES
  IMPORTED_LOCATION             "${CI_ROOT}/libcurl-impersonate.a"
  INTERFACE_INCLUDE_DIRECTORIES "${CI_ROOT}/include")
```

Pin the version and checksum — an unpinned fingerprint library is a tool that breaks on a
Tuesday.

**Release matrix:** Linux x86_64 (gnu + musl), Linux arm64, macOS arm64 + x86_64, Windows
x86_64. Build in CI on tag, strip, attach to the release. The musl build makes the "runs
anywhere" claim true on minimal containers — worth having from the start, since static
linking is the entire premise.

## 11. Repository layout

```
animepahe-cxx/
├── CMakeLists.txt
├── cmake/CurlImpersonate.cmake   # download + pin the fingerprint lib
├── src/
│   ├── main.cpp                  # CLI11 wiring, exit codes
│   ├── http/Client.{h,cpp}       # the only file that includes curl.h
│   ├── http/Challenge.h          # interstitial detection
│   ├── http/Url.{h,cpp}          # parse slug-or-URL -> {host, slug, session?}
│   ├── api/Search.{h,cpp}        # S1
│   ├── api/Episodes.{h,cpp}      # S2 — paginate, keep real numbers
│   ├── api/PlayPage.{h,cpp}      # S3 — mirror selection
│   ├── extract/Packer.{h,cpp}    # S5 — the volatile part, isolated
│   ├── extract/PlaylistUrl.{h,cpp}
│   ├── hls/Playlist.{h,cpp}      # m3u8 parse
│   ├── hls/Downloader.{h,cpp}    # curl_multi window, retries
│   ├── hls/Decrypt.{h,cpp}       # AES-128-CBC via BoringSSL
│   ├── hls/Remux.{h,cpp}         # ffmpeg -c copy
│   ├── config/SiteProfile.h      # host + cookie + UA + target, one record
│   └── config/Store.{h,cpp}      # load/save, 0600, platform dirs
├── tests/fixtures/               # saved API + player page responses
└── docs/protocol.md              # sections 3–4, kept current
```

The boundary that matters: `extract/` holds everything depending on a third party's
obfuscation choices, `http/` everything depending on Cloudflare's. Those two directories
need edits when the site changes; nothing else should.

## 12. Milestones

| # | Goal | Exit test |
| --- | --- | --- |
| M0 | Spike the unpacker — in Python, before any C++ | A printed `.m3u8` URL that plays in mpv |
| M1 | Fingerprint proof in C++ (~30 lines) | JA4 changes with the target; search returns JSON not HTML |
| M2 | Read-only CLI: `auth`, `search`, `episodes`, `url` | `animepahe url <slug> --episode 12` prints a playable URL |
| M3 | Single-episode download, correctness before speed | A complete mp4 that plays end to end |
| M4 | Concurrency, resume, ranges, progress | A killed run resumes without refetching completed segments |
| M5 | Release engineering: CI matrix, stripped static binaries | A downloaded binary runs on a clean machine with no runtime |

## 13. Risks

| Risk | Likelihood | Response |
| --- | --- | --- |
| Cloudflare stops accepting replayed cookies | Low now, permanent possibility | No in-process mitigation. Ends this approach for every client in the class, the bash tool included. Accept as the load-bearing assumption; keep the HTTP layer swappable |
| The site changes domain | High — it happens regularly | Expected, not exceptional. The host lives in the site profile and is refreshed by the `auth --url` step a domain move already forces. Nothing is hardcoded, so this is a config change rather than a release |
| The mirror changes its obfuscation | Medium — it has before | Confined to `extract/`. QuickJS fallback. Fixture tests tell you the day it happens |
| Chrome outpaces available impersonation profiles | Continuous | Already shown tolerant (159 cookie on a 154 profile). Keep `--target` user-facing, bump the pinned library on a schedule |
| The wrong libcurl gets linked, impersonation silently stops | Medium during setup | The M1 JA4 assertion, kept as a permanent test. Most likely day-waster |
| HLS edge cases — byte ranges, discontinuities, init sections | Medium | Fail clearly on unsupported directives rather than producing a corrupt file |

## 14. Testing

- **Fixtures over live calls.** Save a real search response, a paginated release listing, a
  play page and a player page into `tests/fixtures/`. Parser tests run offline and
  deterministically. Re-record deliberately when something breaks.
- **Unpacker tests are the valuable ones** — known packed input, known URL output. This is
  where regressions land.
- **Pagination with `last_page > 1`** — easy to get wrong, invisible until a long series.
- **Non-1-based numbering** — assert a 12–23 listing resolves `--episode 12` to the first
  entry and rejects `--episode 1`.
- **URL parsing, table-driven.** Bare slug, `/anime/<slug>`, `/play/<slug>/<session>`,
  scheme-less input, trailing slashes, mixed-case hosts — and the refusal case: a URL whose
  host differs from the stored cookie's domain must be rejected, not quietly used.
- **One opt-in live smoke test**, env-gated, never in CI. The only way to detect that the
  protocol moved.
- **The M1 JA4 assertion**, kept permanently. It guards the project's one irreplaceable
  property.

### On the existing tool

Keep the Docker setup while this is being built. It resolves slugs, lists episodes and
writes the metadata JSON that makes good fixtures — and it is the reference implementation
for S1–S3, which it performs correctly.
