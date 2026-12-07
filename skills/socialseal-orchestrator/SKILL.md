---
name: socialseal-orchestrator
description: >-
  Use this skill when the user requests a multi-stage content calendar, content plan or production programme combining research, videos, carousels, and editor handoff. Coordinate only the requested creative deliverables.

license: MIT
metadata:
  socialseal:
    phase: orchestration
  tags:
    - socialseal
    - orchestration
    - routing
    - workflow
    - getting-started
---

# SocialSeal Multi-stage Production

Use this guidance for an explicitly requested production programme. Routine group reads, named-account metrics, supplied-video analysis, exports, and compound analytical requests work through the host's direct tools without this skill.

Agree the requested delivery state: plan, brief, draft, externally edited rough cut, editor-ready, or post-ready export. Read `references/creative-production-gates.md` for the stages that apply to those deliverables. Reuse approved inputs and decisions.

- Retrieve available brand facts and evidence. Use strategy-readiness only when missing foundations affect the creative work; missing strategy does not prevent reading existing evidence.
- For demand research, preserve the requested markets, languages, platforms, and sample. Use opportunity or competitor analysis guidance only when that analysis is requested or needed for the production.
- For content calendars and posting schedules, use `socialseal-social-plan-builder` for composition, cadence checks and revision consistency. Calendar-only requests do not require generating every brief.
- Route every video/editor/UGC brief request, including Word/PDF delivery, to the SocialSeal brief engine through `socialseal-creator-briefing`: get the free quote (`quoteOnly: true`), then run the brief. Briefs are generated from a Study: reuse an existing one, or offer the Study subjects a `study_needed` result proposes and start one only with the user's price approval. A brief from an existing Study is quoted at 0 credits; check credits and scope the briefs only when a quote shows a price, and if credits are short, tell the user the upgrade options. Write a brief by hand only when the engine can't run, and open the answer with the reason. Loading a skill does not execute generation.
- For creative production, use the relevant concept, reference-video (Study), brief, asset, or carousel skill when its guidance improves the deliverable. Load only the current task's instructions.
- Keep one `opportunityKey` across the brief and handoff, and cite the Study revision behind them. SocialSeal does not assemble generated videos or export FCPXML; deliver source clips and briefs to the user's editor.
- Apply demand, benchmark, asset, prototype, and final-QA gates only to the creative artifacts they protect. Present material creative choices, not routine execution questions.
- New collection and external effects retain the operation's quote, approval, budget, and idempotency requirements. Reuse authorization already given for the same scope.
- Cite scoped evidence and distinguish observations, sampled statistics, and creative inference. Every claim about a specific video, creator or competitor account, and every row of an example table, carries the public URL the tool returns for it; mark data without a URL as `source: workspace data, no public link`. See "Public links for every example" in `references/socialseal-data-contract.md`. Do not substitute unverified location imagery without the user's choice and a caveat.

Before the final answer, check, wait for and read every search, Study and collection started in the turn, and name any still pending with what the answer lacks (`references/mcp-and-cli-usage.md`, "Before the final answer").

For access, actual schemas, artifact reading, and polling, read `references/mcp-and-cli-usage.md`. The host discovers and composes tools directly; a semantic resolver or prescribed workflow is never a prerequisite. Keep a compact artifact/decision manifest only for a large production task.
