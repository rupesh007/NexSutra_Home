# NEX-HOME-IOT-001 — NexSutra Website Product Repositioning

## Baseline and publication

- Repository: `rupesh007/NexSutra_Home`
- Working branch: `website/iot-camera-positioning`
- Base branch: `main`
- Baseline commit SHA: `098b8f053be8a2c413746e532780831473f74ad1`
- Remote synchronization: `git fetch origin main` initially failed because DNS could not resolve GitHub. Before PR creation, `git ls-remote origin refs/heads/main` returned `098b8f053be8a2c413746e532780831473f74ad1`, matching the checked-out `HEAD` and local `origin/main`; the remote baseline was therefore verified unchanged.
- Implementation commit SHA: `9a44dd8455650bf9be3158a1e70cde0cb4c753eb`
- Pull request: https://github.com/rupesh007/NexSutra_Home/pull/1 (open; not merged)

## Implementation summary

- Repositioned NexSutra as a modular, vendor-agnostic IoT platform for ISPs, retaining “Connecting Networks. Enabling Intelligence.”
- Presented ISP-branded white-label cameras and compatible legacy camera integration as the first product vertical’s two offerings.
- Replaced the architecture graphic with direct and gateway camera integration paths through one platform.
- Replaced the interactive deployment selector with white-label, legacy integration and mixed deployment options, keeping selected state, tab indices and panel labels synchronized.
- Refocused commercial value, audience, contact copy and roadmap on ISP camera services and future IoT expansion.
- Clarified lab demonstrations and planned capabilities; avoided claims of universal camera compatibility, commercial readiness, verified financial outcomes or finished field/ODM integration.
- Updated README positioning. No CSS changes or dependencies were needed; existing responsive, animation and reduced-motion styles remain in place.

## Changed files

- `index.html`
- `script.js`
- `README.md`
- `reports/tasks/NEX-HOME-IOT-001.md`

Pre-existing working-tree changes to `.DS_Store` and the infographic assets were left untouched and excluded from the implementation commit.

## Acceptance criteria

| ID | Result | Evidence |
|---|---|---|
| HOME-AC-01 | PASS | IoT platform is primary in page title metadata, hero and platform section. |
| HOME-AC-02 | PASS | White-label camera offering includes ISP branding and requested product direction. |
| HOME-AC-03 | PASS | Legacy integration offering specifies RTSP/ONVIF, compatible NVR/DVR, gateway integration and conditional compatibility. |
| HOME-AC-04 | PASS | Searched `index.html`, `script.js`, `styles.css` and `README.md`; obsolete network management copy removed. |
| HOME-AC-05 | PASS | Architecture diagram presents subscriber experience, IoT platform and both camera integration paths. |
| HOME-AC-06 | PASS | Node harness exercised all three selector clicks, updated panel/selection states and ArrowRight navigation. |
| HOME-AC-07 | NOT VERIFIED | CSS includes 1020px, 820px and 600px breakpoints, but browser layout could not be rendered at 390, 768 or 1440px. |
| HOME-AC-08 | PASS | HTML parser found no missing internal anchor targets, duplicate IDs or missing local references. |
| HOME-AC-09 | NOT VERIFIED | No browser was available for console inspection. Selector interaction harness completed without errors. |
| HOME-AC-10 | PASS | Copy distinguishes local lab demonstrations from product direction, planned validation and future capabilities. |
| HOME-AC-11 | PASS | Existing logo, tagline, colors, typography and visual system retained. |
| HOME-AC-12 | PASS | No frameworks, runtime dependencies, backend services or infrastructure added. |
| HOME-AC-13 | PASS | README describes IoT positioning, camera offerings, compatibility limits and maturity. |
| HOME-AC-14 | PASS | Implementation and report are committed on the dedicated branch, pushed to GitHub, and PR #1 targets `main`; it remains unmerged. |

## Verification evidence

- `node --check script.js` — passed.
- `git diff --check` — passed before commit.
- Python HTML parser — zero duplicate IDs, missing anchor targets or missing local files.
- Node selector harness — all three deployment options updated panel text and `aria-selected`; ArrowRight moved focus and selected the next option.
- Content search across website source and README — no remaining obsolete ISP network management products or technology references.
- Browser screenshots and viewport rendering — **NOT VERIFIED**; neither a browser executable nor Playwright/Selenium was available.
- Remote baseline freshness — verified with live `git ls-remote` (matches baseline SHA). Branch push succeeded and PR #1 was created targeting `main`.

## Product positioning assumptions and limitations

- The site presents smart camera solutions as the first IoT vertical while leaving room for additional device categories.
- Existing camera integration is conditional on device/system compatibility; no universal compatibility is implied.
- The prior website described local lab demonstrations of signaling, control, media integration and virtual camera simulation. This report retains that maturity statement as evidence from the existing site; it does not assert production readiness.
- The TechMind pilot collaboration reference is retained without expanding its claims.
- Contact remains the existing non-functional placeholder.
- Final implementation commit SHA: `9a44dd8455650bf9be3158a1e70cde0cb4c753eb`. Pull request: https://github.com/rupesh007/NexSutra_Home/pull/1 (open, not merged).
