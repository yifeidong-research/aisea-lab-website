# AI-SEA Lab Website — Progress Index

> One line per session/follow-up unit, newest month first. Use the ID to jump directly
> to the full detail in the matching monthly shard (`grep '\[id\]' memory-bank/progress/<month>.md`).

## 2026-11 (plus Dec 2 follow-up filed in the same shard)
- `[dec3-1]` Dec 3 2026 — added Ross Paull as a new Collaborator (Industry Fellow – AI Assurance &
  Governance, Founder/CEO nTrustus) and introduced honorary titles (Academic Fellow/Industry
  Fellow) for all 7 Collaborators; reordered the Collaborators list →
  memory-bank/progress/2026-11.md#dec3-1
- `[dec2-6]` Dec 2 2026 — reordered the Collaborators section on the People page to a
  user-specified order: RenPing Liu, Sanjay Verma, Nazia Mastali, Tieling Zhang, Xu Wang, Nick Qi
  → memory-bank/progress/2026-11.md#dec2-6
- `[dec2-5]` Dec 2 2026 — redesigned the favicon: retired the leftover green/lime mark (unchanged
  since before the site's monochrome editorial redesign), replaced with a serif "A" monogram
  matching the existing palette and typography → memory-bank/progress/2026-11.md#dec2-5
- `[dec2-4]` Dec 2 2026 — evaluated and declined adding certification badge logos to the
  homepage (trademark/attribution concerns, clashes with minimal aesthetic); added a text-only
  credentials note to the Collaborate page instead → memory-bank/progress/2026-11.md#dec2-4
- `[dec2-3]` Dec 2 2026 — git push over HTTPS failed (GitHub no longer accepts password auth);
  generated a new SSH key pair, had the user add the public key to GitHub, switched `origin` to
  SSH — no credential ever entered in chat, durable fix for future pushes →
  memory-bank/progress/2026-11.md#dec2-3
- `[dec2-2]` Dec 2 2026 — added two new Collaborators: Nazia Mastali (Chief Governance, Risk & AI
  Officer, ARISC; Senior GRC Officer (IRAP), NICE) and Sanjay Verma (Founder/MD, CyberZone
  Global; AI Governance Advisor and Trainer) — photos supplied, no profile URL for either →
  memory-bank/progress/2026-11.md#dec2-2
- `[dec2-1]` Dec 2 2026 — confirmed UTS cybersecurity fully resolved the `aisealab.org` Defender
  block: initially only `www.aisealab.org` was allowlisted, apex `aisealab.org` still blocked
  until the user escalated; both now verified working end-to-end via Playwright MCP →
  memory-bank/progress/2026-11.md#dec2-1
- `[nov26-1]` Nov 26 2026 — diagnosed why `aisealab.org` was unreachable in every browser on the
  user's UTS-managed MacBook Pro while curl/mobile/Windows VM worked fine; root cause: Microsoft
  Defender for Endpoint "Network Protection" (MDM-managed, block mode) blocking the 3-day-old
  domain for browser traffic only — resolved Dec 2, see `[dec2-1]` →
  memory-bank/progress/2026-11.md#nov26-1
- `[nov23-10]` Nov 23 2026 — expanded Collaborate page to 6 categories: added "Evaluation and
  assurance audits" + a workshop/training note, after a brainstorm prompt → filtered 5 candidate
  ideas down to the 2 strongest → memory-bank/progress/2026-11.md#nov23-10
- `[nov23-9]` Nov 23 2026 — added a new Collaborate page (5 risk-screened collaboration
  categories + 3-step process), synthesized from the user's brainstorm after reviewing an
  external lab's collaboration page as a reference point →
  memory-bank/progress/2026-11.md#nov23-9
- `[nov23-8]` Nov 23 2026 — removed individual role/leadership attribution ("Project Leader" /
  "Chief Investigator" etc.) from all 14 Projects entries, reframing the page as the lab's
  project portfolio rather than individual CV credits → memory-bank/progress/2026-11.md#nov23-8
- `[nov23-7]` Nov 23 2026 — populated the Projects page with 14 sanitized entries from the
  user's internal project-list document (client names/dollar values/tech details stripped per
  user instruction) → memory-bank/progress/2026-11.md#nov23-7
- `[nov23-6]` Nov 23 2026 — purchased `aisealab.org` (director-approved), wired it to GitHub
  Pages (DNS + custom domain + auto HTTPS, verified live), then removed the local GitLab
  `origin` remote so GitHub is the sole git storage → memory-bank/progress/2026-11.md#nov23-6
- `[nov23-5]` Nov 23 2026 — migrated to a new public GitHub repo
  (`yifeidong-research/aisea-lab-website`) with GitHub Actions → GitHub Pages auto-deploy;
  GitLab kept as fallback, not deleted — open item: user should rotate/revoke the GitHub
  password + PAT shared in chat → memory-bank/progress/2026-11.md#nov23-5
- `[nov23-4]` Nov 23 2026 — People page converted to a collapsible accordion (native
  `<details>`/`<summary>`): compact one-line summary per person, click/tap to expand full bio —
  addresses "too much scrolling" with many people now added →
  memory-bank/progress/2026-11.md#nov23-4
- `[nov23-3]` Nov 23 2026 — "Started YYYY" now reads "Starting YYYY" for future entry years
  (computed dynamically from the current date, not hardcoded) →
  memory-bank/progress/2026-11.md#nov23-3
- `[nov23-2]` Nov 23 2026 — entry year is now visibly displayed on the People page (e.g. "PhD
  Candidate, UTS · Started 2025") for PhD Students / Master of Research Students, after user
  clarified an earlier internal-only sort field wasn't actually shown →
  memory-bank/progress/2026-11.md#nov23-2
- `[nov23-1]` Nov 23 2026 — added Zehui Cao as a new PhD Students entry (entryYear 2027, ties
  with Megan Zhou and sorts after her by array order) → memory-bank/progress/2026-11.md#nov23-1
- `[nov21-9]` Nov 21 2026 — added `entryYear` to `Profile`; PhD Students / Master of Research
  Students now sort by entry year (earliest first) instead of array order →
  memory-bank/progress/2026-11.md#nov21-9
- `[nov21-8]` Nov 21 2026 — added Remya Sasi Valsala as a new PhD Students entry, using the
  `add-person.md` workflow → memory-bank/progress/2026-11.md#nov21-8
- `[nov21-7]` Nov 21 2026 — created `.clinerules/workflows/add-person.md`, a single shared
  workflow for adding any People-page entry (Core Member/Collaborator/PhD Student/Master of
  Research Student), after a plan-mode discussion on whether per-category skills would help →
  memory-bank/progress/2026-11.md#nov21-7
- `[nov21-6]` Nov 21 2026 — Research page layout fix: research-cycle diagram embedded beside the
  `lab.aim` text (image right, text left) instead of as a full-width banner, after a plan-mode
  review → memory-bank/progress/2026-11.md#nov21-6
- `[nov21-5]` Nov 21 2026 — added YiRan Guo's bio (resolves the open item tracked since
  `[nov21-3]`) → memory-bank/progress/2026-11.md#nov21-5
- `[nov21-4]` Nov 21 2026 — added an AI-generated minimal line-art diagram (research themes as a
  continuous cycle) to the Research page, after a plan-mode options discussion →
  memory-bank/progress/2026-11.md#nov21-4
- `[nov21-3]` Nov 21 2026 — added Yuhong Shi (dual Core Member + PhD Student entry), 3 more PhD
  Students (Torsten Tiltack, YiRan Guo — no bio, Ranzheng Lin), and a new "Master of Research
  Students" category with Peng Qian → memory-bank/progress/2026-11.md#nov21-3
- `[nov21-2]` Nov 21 2026 — reordered People page categories so "PhD Students" renders last,
  after "Collaborators" → memory-bank/progress/2026-11.md#nov21-2
- `[nov21-1]` Nov 21 2026 — moved Nick Qi from Core Members to Collaborators; added Prof Tieling
  Zhang (University of Wollongong) as a new Collaborator → memory-bank/progress/2026-11.md#nov21-1
- `[nov19-7]` Nov 19 2026 — added Megan (Ying) Zhou as two separate People entries (Core Member +
  PhD Student, same photo, industry-focused vs. research-focused bios); new `'PhD Students'`
  category added to the `Profile` type and `people.astro` → memory-bank/progress/2026-11.md#nov19-7
- `[nov19-6]` Nov 19 2026 — added physical address (Level 12, Building 2, UTS) to the Contact
  page → memory-bank/progress/2026-11.md#nov19-6
- `[nov19-5]` Nov 19 2026 — swapped home hero background to UTS Central (Building 2) photo per
  user's follow-up link, added required CC BY-SA 4.0 attribution caption → restarted local
  preview server (had stopped after prior session's verification) →
  memory-bank/progress/2026-11.md#nov19-5
- `[nov19-4]` Nov 19 2026 — home page hero redesign: emphasised UTS Data Science Institute
  affiliation in the eyebrow text, added a CC0 UTS building photo (Dr Chau Chak Wing Building)
  as a grayscale/gradient-overlaid hero background → memory-bank/progress/2026-11.md#nov19-4
- `[nov19-3]` Nov 19 2026 — reordered Collaborators list so Prof RenPing Liu appears before Dr Xu
  Wang (pure array reorder, no content change) → memory-bank/progress/2026-11.md#nov19-3
- `[nov19-2]` Nov 19 2026 — added Prof RenPing Liu as a second "Collaborators" person; discussed
  and declined a strict "UTS staff = Core Member" rule (would flip Xu Wang and Nick Qi
  inconsistently) → memory-bank/progress/2026-11.md#nov19-2
- `[nov19-1]` Nov 19 2026 — added Dr Xu Wang as a new "Collaborators" category person on the
  People page (new category added to `Profile` type), photo converted from WebP to JPEG via
  `sips` → memory-bank/progress/2026-11.md#nov19-1
- `[nov18-4]` Nov 18 2026 — memory bank initialized for this project, modelled on
  `pia_copilot_backend`'s indexing method (projectbrief/activeContext/systemPatterns/
  productContext/techContext + progress/<month>.md shards + progress/INDEX.md) →
  memory-bank/progress/2026-11.md#nov18-4
- `[nov18-3]` Nov 18 2026 — removed the "Leadership" category entirely (user: senior academics
  may not want to join under existing members' leadership titles); all 4 people now "Core
  Members" with title+affiliation role text; final display order Fang Chen → YiFei Dong → Kun
  Yu → Nick Qi (Fang moved ahead of the user per his own request, out of respect for her being
  his DSI director) → memory-bank/progress/2026-11.md#nov18-3
- `[nov18-2]` Nov 18 2026 — People page restructured into categories (Leadership/Core Members);
  added Nick Qi as a Core Member (photo from hcai-lab.org), later rewrote his bio to third
  person + condensed to 3 paragraphs → memory-bank/progress/2026-11.md#nov18-2
- `[nov18-1]` Nov 18 2026 — Research page rewritten to mirror HCAI Lab's structure (aim/research
  areas/approach/partnership/recruitment contact box), using AI-SEA's own themes →
  memory-bank/progress/2026-11.md#nov18-1
- `[nov16-4]` Nov 16 2026 — People/Publications built up from empty to real content; publication
  sourcing switched from UTS profile scraping (truncation-limited) to CrossRef API by ORCID,
  ending at 45 deduplicated 2024–2026 papers (unfiltered by topic) →
  memory-bank/progress/2026-11.md#nov16-4
- `[nov16-3]` Nov 16 2026 — full visual redesign from forest-green/card-heavy style to a
  monochrome editorial/academic style, per explicit user dislike of the original "AI-generated"
  look → memory-bank/progress/2026-11.md#nov16-3
- `[nov16-2]` Nov 16 2026 — GitLab pipeline verified success via a temporary self-hosted
  project-scoped runner (registered + run + fully unregistered/deleted same session, per user
  decision to avoid any UTS-admin involvement) → memory-bank/progress/2026-11.md#nov16-2
- `[nov16-1]` Nov 16 2026 — initial handoff: astro security upgrade (6.4.8→7.4.12, 0
  vulnerabilities), GitLab source push (688ff5c, no force), Azure SWA Free eligibility confirmed
  (nothing provisioned), .au/.com.au domain registrar gap identified →
  memory-bank/progress/2026-11.md#nov16-1
