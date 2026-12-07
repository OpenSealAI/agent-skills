# Changelog

## Unreleased

- Growth audit: read the answers the user gave when signing up to the app (`setup.onboarding` in `socialseal_get_current_workspace`: brand website, handle and competitors, platforms, markets, goals and role; SOC-1373). The research starts from them, the diagnostic shows them for the user to correct, and the audit no longer asks for them again. Saved answers fill gaps behind the conversation, a published Strategy and newer notes; the audit reuses any target stated in the saved objective and asks only for what is missing. Plugin version unchanged.
- Move `creator-vet` to its own repository, [OpenSealAI/creator-vet](https://github.com/OpenSealAI/creator-vet). The Claude directory refused the plugin version that added it (aaf63ab) under its policy on scoring or ranking a named person for a decision about them, and it scans every file in this repository. The full MIT `LICENSE` text from that commit stays. Plugin version unchanged.
- ChatGPT/Codex manifest: listing fields the OpenAI console requires and the live listing uses (name SocialSeal, subtitle, category Business & Operations, support URL, logo and composer icon, 25 keywords). Upload it with `name` set to the listing's package name (`app-6a8e…`).
- ChatGPT/Codex and Cursor manifests move to 0.10.0 with the Claude plugin: their descriptions and keywords now cover the growth audit and growth planning skills and AI answers. The ChatGPT/Codex package previously shipped at 0.8.2 and the Cursor manifest still described only creator analytics.
- Claude directory: move the Python checks (`scripts/`, `tests/test_*.py`) to the `ci-tooling` branch, which CI checks out. The directory refuses scripts in plugins from unverified organisations, and that refusal had held every version since 0.9.0. Plugin version unchanged.
- Cite a public URL for every video, creator or competitor claim (agent-skills#9): the shared data contract gains "Public links for every example" (link beside each claim, one link per example-table row, `source: workspace data, no public link` when the data has no URL). The orchestrator, evidence reference, competitor analysis, reference video analysis, performance readout, opportunity analysis, management reporting, creator discovery and creator evaluation skills, and the measurement readout template, apply it. Plugin version unchanged; the release PR sets it.
- Save and reuse target segments (agent-skills#10). `references/creative-production-gates.md` gains "Save and reuse target segments": when a conversation identifies a target segment or buyer, offer to save it as a Strategy draft (`socialseal_propose_brand_strategy`) or a pinned workspace note (`socialseal_create_workspace_note`), and read the Strategy and workspace notes (`socialseal_get_brand_strategy`, `socialseal_get_core_workspace_notes`, `socialseal_search_workspace_notes`) before choosing who to write for, naming the segment used as `Writing for: <segment> (source: ...)`. Creator briefing, video concepting, the social plan builder and growth planning read first and name the segment; opportunity and competitor analysis and strategy readiness offer to save what they find. A segment is not proposed into the Strategy while another draft is waiting (it is saved as a note instead); notes carry their scope (brand or campaign, with dates) and status (hypothesis or confirmed), and a campaign segment is reused only for that campaign. Growth planning bundles the rule and reads `segments/` notes beside the audience map.
- Route video, creator, UGC and editor brief requests to the SocialSeal brief engine (agent-skills#12): check credits, quote with `quoteOnly: true` on `socialseal_generate_brief` or `socialseal_start_brief_run`, then run with the same `idempotencyKey` and no `quoteOnly` (omit `maxCostUsd`; the brief tools take the credit quote), and poll `socialseal_get_brief_run`. `upgrade_required` returns the upgrade link and the briefs that fit current credits. Hand-written briefs are a declared fallback, used only when the engine can't run, with the reason in the first line of the answer. Updates the orchestrator, creator briefing, video concepting, growth planning, social plan builder and content adjustment skills plus the shared pipeline and MCP references. Briefs from an existing Study are free, so they are never capped by the balance; `socialseal_retry_brief_run` is used only with a `runId`; a run whose outcome is uncertain is checked with `socialseal_get_brief`, never resent automatically.

## Claude plugin 0.10.0

- Add `socialseal-growth-audit` and `socialseal-growth-planning` (SOC-1249, SOC-1257; 24 skills). The audit researches the brand first, asks the user to confirm the diagnostic and state their growth objectives, maps niches, jobs, worries, answer gaps and the brand's edge, saves an audience map and proposes a Brand Strategy. Planning runs exploration (cheap organic experiments across accounts, messages and formats) alongside exploitation (repeating and scaling what works through accounts, creators and paid boosting), always keeping at least 10% exploration. Both keep their state in workspace notes with fixed keys (`growth/audience-map`, `growth/plan`, `growth/routine`).
- Prototype fixes (10–11 Nov runs in ChatGPT, Claude Code and claude.ai): the audit asks for a numeric objective, weekly production capacity and where accounts post from; asks each AI engine through the `engine` argument with three to five buyer questions per niche; studies at least 6 on-topic videos; takes the baseline's first capture; keeps pinned notes short; and flags pinned notes that contradict the Strategy. Planning looks notes up by key, and generates and reviews one brief before the rest.
- Claude listing: describe the Growth workflow; drop the Cursor manifest's `logo` field, which held the directory check.

## Claude plugin 0.9.0 (unreleased)

Breaking: the Blueprint and single-video analysis tools are gone, so the Claude plugin version moves past 0.8.3 and Claude Code refreshes cached 0.8.3 installs.

- Generate every brief from a Study (SOC-1023, SOC-1025): pass a Study revision as `studyContext`, or continue a series with `continuesBriefId` and `continuationId`. On `study_needed`, offer the returned reuse Study or candidate subjects, start the one the user picks with `socialseal_start_study`, run paid Video DNA only after the user approves its price (`maxCostUsd` or `approvedCredits`, with an `idempotencyKey`), then retry the brief. Requires MCP catalogue `2026-10-24.study-only-briefs.v1`.
- Recover from a wallet `price_changed` as the response directs: it carries no price, so get a fresh quote without approval fields, have the user approve the returned price, then resend with a new `idempotencyKey`. Keep the original key for timeouts, uncertain outcomes and retries of an unchanged accepted request.
- Study supplied videos with `socialseal_start_study` and `socialseal_get_study`; `socialseal_analyse_public_video` and `socialseal_get_video_evidence` have been removed.
- Send an `idempotencyKey` on every `socialseal_start_study` call, including the first price request (SOC-1053: every priced action requires one). Keep it through approval and retries; a new key starts new billable work.
- Retire `socialseal-blueprint-builder` (SOC-1024; 22 skills): the Blueprint tools and `socialseal_save_brief` have been removed. Asset planning and generation prompts follow the brief's shot-list steps instead of blueprint panels, and the validator rejects guidance that names the removed tools.

## Claude plugin 0.8.3 (unreleased)

- Collect Instagram and TikTok accounts with the single `socialseal_collect_account` action (SOC-952); quote first and confirm the paying workspace.
- Claude Code signs in to the bundled hosted connector with `/mcp`; remove the local stdio device-login guidance that stored a key on the user's machine.
- Add the Claude directory listing name, icon, and documentation, support, privacy and terms links.

## 0.8.2 (unreleased)

- Use named MCP operations and typed arguments across active skills and bundled references.
- Add read-only tracking-group completeness guidance and remove the public discovery/schema/dispatcher workflow.
- Remove semantic dispatcher and standalone CLI fallbacks, and validate their wording in active guidance.
- Use the named Explore start preview to obtain the server-owned plan fingerprint before acquisition.
- Require the coordinated MCP retirement release and host bundle refresh before rollout.

## 0.8.1

- Route content calendars and editor briefs to focused guidance, preserving decisions, cadence and current versions.
- Make brief generation, reading, revision and export discoverable with correct MCP examples and explicit context handoff.
- Define metric scope, coverage and inference limits while preserving direct-action routing and retired-tool removals.

## Cursor package 0.8.0

- Added a Cursor-format manifest for the hosted SocialSeal MCP connection and the focused creator-evaluation skill.
- Included the SocialSeal logo and documented local loading, account requirements, and pending Grok marketplace compatibility.

## 0.8.0

- Removed remaining persisted mapping/editSpec instructions; clarified external generation and editor timelines, and validate retired wording plus canonical bundled-reference consistency.
- Aligned with SOC-349 retirement: removed Asset Studio generation and CapCut/FCPXML skills from active distribution.
- Retained blueprint/brief generation and source-clip upload/read; updated routing and bundled references to deliver an editor handoff without retired mapping, creative-pack, or generated-asset calls.

## 0.7.0

- Added a native ChatGPT/Codex plugin manifest and bundled hosted SocialSeal MCP configuration.
- Expanded marketplace discovery metadata for social video, short-form video, TikTok, Instagram, Xiaohongshu/XiaoHongShu/RedNote, Douyin, creator/UGC, content strategy, competitor analysis, and discoverability jobs.
- Split installation guidance by ChatGPT/Codex, Claude Cowork, Claude Code, and skills-only use.
- Documented the OpenAI **With MCP** submission requirement and local ChatGPT developer-mode connection flow.
- Added a discovery regression fixture and public submission checklist.

## 0.6.0

- Rewrote all 23 existing skill descriptions around concrete user-language triggers
  so SocialSeal routing activates for content plans, videos/carousels, benchmark
  requests, asset-bank production, search-demand questions, creator discovery, and
  measurement work even when the user does not name the internal skill.
- Added shared creative-production gates: delivery contracts, brand utility,
  demand/topic choices, benchmark and tiered Video DNA choices, rights/location-aware
  asset selection, representative prototypes, final QA, precise delivery states, and
  a workflow audit manifest.
- Added `socialseal-carousel-production` (24 skills total) for evidence-grounded
  carousel creative direction, asset mapping, prototype approval, rendered slide
  production, mobile-view verification, and post-ready QA. It explicitly rejects
  ungrounded AI-template defaults and unverified location imagery.
- Strengthened strategy readiness with a brand utility bank and hard exclusions;
  added a focused one-off versus reusable setup branch when no tracking group exists;
  and prevented briefs, shot lists, blueprints, or Asset Studio rough cuts from being
  mislabeled as finished content.

## 0.5.0

- Made discoverability / share-of-voice measurement a first-class, findable workflow: rewrote `socialseal-discoverability-tracking` so it measures a brand-vs-competitor snapshot (keyword coverage, rank-weighted and views-weighted share of voice, best rank) as well as tracking over time. It now bundles `references/metrics-glossary.md`, defines the last-mile computation with a worked example, requires metric tables and a chart (via the `dataviz` skill), and leads ranked data access with `search_results_enriched`.
- Fixed routing so visibility-measurement questions reach the right skill: `socialseal-orchestrator` now routes "how do we compare with <competitor> on discoverability / share of voice?" to `socialseal-discoverability-tracking`, instructs the agent to load the routed skill's instructions, and `socialseal-competitor-content-analysis` now guards against answering measurement questions with a content-pattern matrix.
- Added "share of voice" to the `socialseal-opportunity-analysis` description so the skill is discoverable for visibility-gap work.

## 0.4.1

- Fixed the Claude marketplace manifest so `OpenSealAI/agent-skills` syncs: the plugin `source` now uses the required `./` prefix (Claude rejected the previous `"."` at sync time with "Marketplace sync failed"), and the non-standard `displayName` field was removed for compatibility with older Claude clients. The plugin now appears in the marketplace as `socialseal-agent-skills`.

## 0.4.0


- Added three strategy skills that close gaps in creator sourcing and demand sensing (23 skills total): `socialseal-creator-discovery` (shortlist creator-shop partners by market, language, and destination/topic authority using enriched ranked search rows and rank-weighted surfacing instead of follower/vanity metrics), `socialseal-bilingual-demand-monitoring` (map the explicit local-language vs English search-demand split across language-clean tracking groups, bridge terms via search-journey `englishGloss`/`canonicalKeyword`, and catch micro-trends early), and `socialseal-predictive-demand-routing` (source early leading-indicator signals via periodic `search-journey-run` and `google-ai-search` runs plus rank/surfacing velocity to back campaign resource allocation and fast-track activity/tour onboarding).
- Grounded the new skills in live-validated tool behavior: `search_results_enriched` exports for creator authority, async `search-journey-run` (poll `journey_run`) for keyword expansion with per-keyword language/gloss/score, and `get-google-ai-search-runs`/`get-google-ai-search-results` for numeric Google AI runs. Documented gotchas (row-level `language` can be blank; `creator_signatures`/`cluster_insights` require a precomputed `clusterRequest`; synchronous journeys can 504; numeric AI-run status uses the dedicated read function).
- Bundled the cited references into each new skill directory so single-skill installs remain self-contained.

## 0.3.0

- Added a lightweight always-on `socialseal-orchestrator` entry-point skill that checks foundations first and routes to the right skill in the right order, plus a `socialseal-strategy-readiness` skill that diagnoses strategy foundations (personas, pillars, brand voice, goals) and SocialSeal setup and guides the user to define what is missing using SocialSeal research (20 skills total).
- Made attribution human-readable across skills: cite `"keyword" [market, platform]`, video title/URL, and `@author_handle`; `video_uid`/`search_result_id` are demoted to an internal traceability note.
- Added `references/evidence-and-confidence.md` defining three evidence tiers (hard measurements that are exact not estimates, scoped statistics with selection bias, and anecdotal creative exemplars), threaded through the analysis and creative skills to prevent over/underconfidence.
- Added `references/strategy-foundations.md` (plain-language concept glossary and SocialSeal-backed derivation methods); updated `references/socialseal-data-contract.md` and `references/metrics-glossary.md`.

## 0.2.0

- Added the SocialSeal vNext production engine across skills: new `socialseal-reference-video-analysis`, `socialseal-blueprint-builder`, and `socialseal-asset-studio-generation` skills (18 total).
- Rewired `socialseal-creator-briefing` to the vNext briefs engine, and re-anchored `socialseal-video-concepting`, `socialseal-asset-planning`, `socialseal-generation-prompts`, and `socialseal-capcut-export-prep` around blueprints, shot panels, the clip library, and FCPXML finishing.
- Documented MCP meta-tool usage (`socialseal_call_tool` etc.) and exact export-column attribution; added `references/production-pipeline.md` and `references/mcp-and-cli-usage.md`.
- Made skills self-contained by bundling cited references/templates per skill.
- Trimmed frontmatter to spec-recognized keys and fixed Claude Code `--plugin-dir` usage.

## 0.1.0

- Initial public SocialSeal Agent Skills scaffold.
