---
name: creator-vet
description: >-
  Use this skill when vetting a shortlist of 3–15 creator handles for a category and market using SocialSeal. Check where they rank for buyer searches on TikTok, Instagram and YouTube, compare week-one attention with later search appearances, and find up to five evidenced creators outside the shortlist before choosing whom to contact or pay.
license: MIT
---

# Check who shows up before you book a creator

## Set the scope

Take 3–15 distinct platform-qualified handles or profile URLs, a category and one buyer market. Match handles case-insensitively within each platform. Use a stable account ID when available and keep identical handles on different platforms separate until identity is verified. Ask for a missing input only when it changes the search or identity. Use supplied buyer phrases and languages. Otherwise suggest specific comparison, compatibility or how-to searches and validate the wording with available demand evidence. Keep language variants explicit. Autocomplete indicates wording, and search results show who appeared for that wording.

## Get ranked evidence

1. Use supplied SocialSeal CSV/JSON rows or discover the connected SocialSeal tools. Resolve the requested workspace or use `socialseal_get_current_workspace`. Read existing ranked captures or a `search_results_enriched` export for an existing group when its scope fits. Use `socialseal_check_keyword_demand` to check new phrasing if needed. Match platform, query, market, language and capture window before using any row.
2. For a fresh capture, use `socialseal_search_videos` for each required query, platform and region. Inspect the current schema and quote the bounded scope with `quoteOnly: true`. Follow the host's spend and approval controls. Use one idempotency key per intended search and reuse it on retry. Read an immediate cached result as cached, with its capture date. Poll an admitted job by its returned `jobId` and `workspaceId` with `socialseal_get_video_search`. If any job remains pending or fails, report what is available and name the affected searches.
3. Where supported, use `socialseal_get_creator_profile` and `socialseal_get_creator_recent_posts` to resolve ambiguous identities and obtain stored account metrics. A ranked post is evidence of an appearance for that query. A profile or an account timeline establishes identity and posting context. If the connector is unavailable, use a supplied SocialSeal export or request one with platform, market, query, capture time, handle, rank and public post URL. Keep evidence gaps visible.

## Turn the results into a shortlist

- **Supplied creators.** For each account, give its best observed rank, the matching queries out of the comparable searches completed on that platform and market, capture date and strongest linked post. Count a creator once per query even when several videos appear. Use `Absent from this sample` only for completed searches with usable results. Use `Unverified` for ambiguous identity or missing evidence. Label an inference about partnership fit as a judgement and give the next step.
- **After the first week.** For attention decay, compare cumulative view gains in the first seven days after publication and the following seven days, using comparable snapshots near publication, day 7 and day 14. Show the observed change and dates. For continued discovery, look for the same post in repeat captures of the same query, platform and market at least seven days apart. A dated post older than seven days appearing in a single capture is an older post found in that search. Mark week-one decay and repeat discovery as unknown where their evidence is missing. Use provider publication time for age and search capture time for rank.
- **Creators you missed.** Exclude supplied identities and accounts identified as brand-owned. Within comparable platform and market scopes, rank alternatives by distinct buyer queries matched, then by median of each query's best rank. Among close results, favour smaller accounts where follower counts are known. Include up to five supported picks with the query, rank, post URL and why the creator is worth checking. A short list is a valid result.

Lead with whom to contact or review and why. Follow with the shortlist, alternatives and scope. Give each claim its platform, market, query, rank and capture date where available. Use public post and profile URLs exactly as returned or supplied. If a public URL is missing, label the workspace source and keep the claim provisional. Treat views as post totals and market as the search capture setting. Keep purchase, audience and performance claims within the evidence.
