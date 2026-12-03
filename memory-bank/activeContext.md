# AI-SEA Lab Website — Active Context

> **This file updates most frequently.** It captures the last 2 session-days as a compact INDEX
> (one line per unit of work, with a stable ID). Full narrative detail for each unit is written
> ONCE, directly into `memory-bank/progress/<month>.md` at the time the unit is resolved — never
> duplicated here. Only units that are **still open** (have an unresolved "Not yet done") keep
> full detail in this file; once resolved, they collapse to their index line. When a 3rd
> session-day would be added, the oldest day's index lines are dropped (nothing is lost — the
> detail already lives in `progress/`). See `memory-bank/progress/INDEX.md` for the full
> cross-month table of contents.

## Dec 3 2026 — Index

- `[dec3-1]` Added Ross Paull as a new Collaborator (Industry Fellow – AI Assurance & Governance,
  Founder/CEO nTrustus) and introduced honorary titles (Academic Fellow for the 3 academic
  Collaborators, Industry Fellow for the 4 industry-practitioner Collaborators, Ross included);
  reordered the Collaborators list to RenPing Liu, Tieling Zhang, Xu Wang, Ross Paull, Sanjay
  Verma, Nazia Mastali, Nick Qi; same-day follow-up removed the redundant "Collaborator;" prefix
  from every Collaborator's `role` string (category already shown as the section heading) — done
  → `progress/2026-11.md#dec3-1`

## Dec 2 2026 — Index

- `[dec2-6]` Reordered Collaborators to: RenPing Liu, Sanjay Verma, Nazia Mastali, Tieling Zhang,
  Xu Wang, Nick Qi (user-specified order) — done → `progress/2026-11.md#dec2-6`
- `[dec2-5]` Redesigned the favicon: retired the leftover green/lime mark from the pre-redesign
  color scheme, replaced with a monochrome serif "A" monogram (white on `--ink`) matching the
  site's established editorial palette; verified legible at 16px — done →
  `progress/2026-11.md#dec2-5`
- `[dec2-4]` Declined to add certification badge icons to the homepage (trademark/attribution
  risk, clashes with minimal aesthetic); added a text-only credentials note to the Collaborate
  page instead — done → `progress/2026-11.md#dec2-4`
- `[dec2-3]` Fixed a GitHub push failure (password auth no longer accepted) by generating a new
  SSH key pair and switching the `origin` remote to SSH — no password/PAT ever entered in chat;
  durable fix for future pushes from this Mac — done → `progress/2026-11.md#dec2-3`
- `[dec2-2]` Added two new Collaborators: Nazia Mastali (ARISC / NICE, information security,
  risk and AI governance) and Sanjay Verma (CyberZone Global, AI governance advisor/trainer) —
  photos + full bios, no profile URL supplied for either — done →
  `progress/2026-11.md#dec2-2`
- `[dec2-1]` Confirmed UTS cybersecurity team fully resolved the Defender Network Protection
  block on `aisealab.org` (`[nov26-1]`) — initially only `www.aisealab.org` was allowlisted
  (apex `aisealab.org` still showed the "blocked by your IT admin" notification), user escalated
  on the same ticket, IT added the second indicator; Playwright MCP re-verified both
  `https://aisealab.org` (redirects to `www` and loads) and `https://www.aisealab.org` now load
  correctly on the user's UTS-managed MacBook — done → `progress/2026-11.md#dec2-1`

### Open items carried forward from Nov 23/Dec 2

- **🔴 GitHub credential rotation (security-sensitive, still open)**: the user's actual GitHub
  account password and a Personal Access Token were both pasted directly in chat during the
  Nov 23 migration/domain work (`[nov23-5]`, `[nov23-6]`). The PAT is still valid/was reused as
  recently as the domain-wiring step. Cline has repeatedly advised rotating the password and
  revoking/regenerating the PAT — **not confirmed done** (asked again Nov 26 and still not
  directly answered). Ask about this proactively next session if it hasn't come up.
- **Individual Projects content**: Projects page still shows the placeholder notice — no
  confirmed individual project write-ups added yet.
- **UTS logo**: not added — needs separate authorisation from the user before any logo image
  is used.
- **Future personal website**: user mentioned wanting a personal site on the same GitHub
  account eventually — unblocked (1 user/org site + unlimited project sites per account
  confirmed), but not started.
- **UTS GitLab project**: still exists remotely (untouched, just no longer referenced by the
  local clone). No decision requested yet on whether to ever formally delete it.
- **Azure**: no longer the active plan (GitHub Pages is live and working) — only relevant again
  if the user explicitly wants to add/switch to Azure in the future; not a pending blocker.
