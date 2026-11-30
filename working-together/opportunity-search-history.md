# Opportunity Search History

Philip requests this bounded exception to the usual rule against activity logs.
Use it for all three opportunity-search skills. Keep preferences and feedback
learnings in their existing domain files, not here.

## Shared Procedure

- Read the relevant section before searching and compare candidates before
  presenting the shortlist. Skip opportunities already shown unless Philip
  explicitly asks to revisit them. Return fewer new matches rather than repeats.
- Match canonical URLs or stable platform IDs. Ignore tracking parameters and
  recognize the same vacancy across portals or translated listings using the
  employer, role, and vacancy details. A repost is not automatically a new
  opportunity. For discussions, match the original post, not its feed URL.
- Use the last-run time for context, not as a hard publication-date cutoff:
  older opportunities may still be unseen and suitable.
- After each actual search, replace that skill's last-run timestamp with the
  actual run time in ISO 8601 with a timezone. Record whether coverage was
  complete, partial, or blocked; do not label an interrupted search complete.
  Update it even when no new opportunities qualify. Configuration edits and
  feedback-only conversations are not search runs.
- Add only opportunities actually shown to Philip, not everything inspected or
  rejected. Store the shown-at timestamp, a short identifying title, employer
  or organization where useful, and a canonical URL or stable ID. Do not store
  full descriptions, comments, cover letters, contact details, author profiles,
  or per-item feedback here.
- Keep at most ten distinct opportunities per skill, newest shown first.
  Merge with existing entries and trim the oldest. If an item is deliberately
  revisited, update its shown-at time rather than adding a duplicate row.
- Save the record with the search report without waiting for feedback. Follow
  `agent-memory` for focused commits and pushes. Preserve unrelated changes and
  report synchronization failures. Never claim history was saved when it was not.
- Missing history means unknown, not proof that no search happened. Do not
  invent past run times or reconstruct opportunities from guesses. This rolling
  window prevents recent repeats; it is not an all-time archive.

## find-agency-opportunities

Last run: 2026-11-12T10:02:04+01:00.
Coverage: Partial. Set and verified Welcome to the Jungle freelance-only
preferences with Paris and broad remote/experience options. Checked empty new
matches and all three Seen pages (24 cards); read eight freelance listings.
Screened both pages of the Freelancermap direct-client software search, all four
pages of the delivery-model query, and one AI-teaching query (17 results).
Read 14 full Freelancermap listings. Verified LinkedIn remote/contract filters
and screened first result pages for project delivery and AI-tool training;
read six full listings. No application recommendations; four near-misses shown.
Search was not exhaustive. No applications or messages sent.

User-reported application status, confirmed 2026-11-06:
- Fiedler Consulting, ElevenLabs training portal: Philip applied.
- usd AG, AI-enabled Security Intelligence PoC: rejected; Philip did not apply.
  Do not resurface either as a new lead. General fit guidance is in
  `business-development.md`.

| Shown at | Opportunity | Canonical URL or stable ID |
| --- | --- | --- |
| 2026-11-12T10:02:04+01:00 | Digital Career Institute - Kubernetes CKA training | https://www.freelancermap.de/projekt/kubernetes-cka-dozent-trainer-freelance-100-prozent-remote |
| 2026-11-12T10:02:04+01:00 | Verlag J. Maiss - Cross-product design system | https://www.freelancermap.de/projekt/ui-ux-designer-in-fuer-produktuebergreifendes-design-system-web-ios-android-windows-macos |
| 2026-11-12T10:02:04+01:00 | Cambridge Spark - GenAI and automation delivery consultant | https://www.linkedin.com/jobs/view/4424862176/ |
| 2026-11-12T10:02:04+01:00 | Komodo Consulting - AI tools trainer | https://www.linkedin.com/jobs/view/4485116355/ |
| 2026-11-06 (exact time not recorded) | Fiedler Consulting - ElevenLabs training portal | https://www.freelancermap.de/projekt/web-portal-um-fertige-elevenlabs-sprachagenten-festpreis-je-baustein |
| 2026-11-06 (exact time not recorded) | usd AG - AI-enabled Security Intelligence PoC | https://www.freelancermap.de/projekt/proof-of-concept-for-an-ai-enabled-security-intelligence-platform |
| 2026-11-06 (exact time not recorded) | COS GmbH - Fleet-management software work packages | https://www.freelancermap.de/projekt/freelancer-fuer-zuarbeiten-an-fuhrparkverwaltungs-software-gesucht |
| 2026-11-06 (exact time not recorded) | MAVI - Agency tooling and AI-agent setup | https://www.freelancermap.de/projekt/agentur-setup-fuer-vibe-coder-llm-erstellen |
| 2026-11-06 (exact time not recorded) | INTRIK - Prototype-to-production work packages | https://www.linkedin.com/jobs/view/4485352871/ |
| 2026-11-05T08:33:39+01:00 | DEK Telecom - Central Linux-management platform | https://www.freelancermap.de/projekt/konzeption-und-implementierung-einer-zentralen-linux-management-plattform-suse-umgebung |

## find-job-opportunities

Last run: 2026-11-30 (exact run time not recorded).
Coverage: Partial. Screened both Station F result pages and sampled LinkedIn,
Welcome to the Jungle, EURAXESS, HelloWork, and employer sites. Read at least
25 full listings and inspected the application forms for the five vacancies shown.

| Shown at | Opportunity | Canonical URL or stable ID |
| --- | --- | --- |
| 2026-11-30 (exact report time not recorded) | Joko - Product Manager, Juno | https://jobs.ashbyhq.com/joko/a2fc393a-56c4-4d9e-825e-ab63f6bfa1fc |
| 2026-11-30 (exact report time not recorded) | BeReal - AI Product Builder | https://jobs.ashbyhq.com/bereal/4a852142-75e2-4f19-b0ca-f57b3e5ac01b |
| 2026-11-30 (exact report time not recorded) | Alan - Fullstack Software Engineer, Mo Companion | https://jobs.ashbyhq.com/alan/eecbe61b-ca24-4251-a0dc-f52ee7969e28 |
| 2026-11-30 (exact report time not recorded) | H Company - Senior Full Stack Engineer | https://jobs.ashbyhq.com/hcompany/c14ed750-6561-4daa-b75d-7a9bfb1d88f9 |
| 2026-11-30 (exact report time not recorded) | Dashlane - Senior Software Engineer, Web | https://job-boards.greenhouse.io/dashlane/jobs/8366806 |
| 2026-11-25T15:11:34+01:00 | Mayday - Software Engineer, AI Product | https://jobs.stationf.co/companies/mayday/jobs/technical-support-specialist_paris_MAYDA_a5xM747 |
| 2026-11-25T15:11:34+01:00 | Craft AI - DevOps Engineer | https://jobs.stationf.co/companies/craft-ai/jobs/devops-engineer-h-f_paris |
| 2026-11-20 (exact report time not recorded) | Alan - Fullstack Software Engineer, Agentic Platform | https://jobs.ashbyhq.com/Alan/3b78382c-b243-46c1-a22e-a67850b21821 |
| 2026-11-20 (exact report time not recorded) | Tsuga - Senior Product Manager | https://jobs.gem.com/tsuga/am9icG9zdDow7m3Oit8ySIykqKUZe2XZ |
| 2026-11-20 (exact report time not recorded) | Inria ARAMIS - Research Engineer, Medical Foundation Model Alignment | https://recrutement.inria.fr/public/classic/en/offres/2026-10648 |

## find-engagement-opportunities

Last run: 2026-11-20 (exact run timestamp not recorded).
Coverage: Partial. Screened 60 result cards across ten past-week LinkedIn
searches covering software operations, data integration, labs, esports,
parking, and maintenance reporting. Read seven direct posts and checked author
activity and relevant replies. Four suggestions shown. Search was not exhaustive.
Saved after read-only mode ended.

| Shown at | Opportunity | Canonical URL or stable ID |
| --- | --- | --- |
| 2026-11-20 (exact time not recorded) | Lalli Consulting Engineers - Dashboard plans weekly work | https://www.linkedin.com/feed/update/urn:li:activity:7528092784864587776/ |
| 2026-11-20 (exact time not recorded) | Zeon - Unitick open-source esports replay analysis | https://www.linkedin.com/feed/update/urn:li:activity:7527298290678403072/ |
| 2026-11-20 (exact time not recorded) | Socar Cape - Operations and finance build internal tools | https://www.linkedin.com/feed/update/urn:li:activity:7528868304313151488/ |
| 2026-11-20 (exact time not recorded) | Presco Plc - Factory maintenance reporting and overlapping job cards | https://www.linkedin.com/feed/update/urn:li:activity:7527736879669092352/ |
| 2026-11-16 (exact time not recorded) | Equipment manual becomes a training simulator | https://www.linkedin.com/feed/update/urn:li:activity:7527665344954408960/ |
| 2026-11-16 (exact time not recorded) | GRID esports - Official Riot match data open access | https://www.linkedin.com/feed/update/urn:li:activity:7526678934999142400/ |
| 2026-11-16 (exact time not recorded) | Property occupancy growth and reserved parking | https://www.linkedin.com/feed/update/urn:li:activity:7525542839603113984/ |
| 2026-11-12T10:01:22+01:00 | PHABIOC - Automation exposes manual workflow adjustments | https://www.linkedin.com/feed/update/urn:li:activity:7525869914562207744/ |
| 2026-11-12T10:01:22+01:00 | ClearFeed - Self-hosted agent investigates production alerts | https://www.linkedin.com/feed/update/urn:li:activity:7524399250961666048/ |
| 2026-11-12T10:01:22+01:00 | Nordstrom - Pipeline migration exposes silent errors and short vendor retention | https://www.linkedin.com/feed/update/urn:li:activity:7525683040375885824/ |
