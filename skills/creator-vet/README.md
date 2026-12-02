# Check who shows up before you book a creator

Put your creator shortlist through the searches a buyer would type. `creator-vet` checks 3–15 handles against ranked results for your category and market on TikTok, Instagram and YouTube. It shows which posts surface, where repeat captures show that they keep surfacing, and up to five creators outside your list worth watching. You get the search, rank and linked post to open before you brief anyone.

## Use it in the assistant you already work in

| Where | Set-up |
|---|---|
| Claude Code | Put `SKILL.md` in `.claude/skills/creator-vet/` in your project, or `~/.claude/skills/creator-vet/` for your account. Invoke `/creator-vet`. To connect SocialSeal manually, run `claude mcp add --transport http socialseal https://mcp.socialseal.co/mcp`, then open `/mcp` and sign in. [Claude Code skills](https://code.claude.com/docs/en/skills) · [MCP set-up](https://code.claude.com/docs/en/mcp) |
| Claude Desktop | Zip the `creator-vet/` folder with `SKILL.md` inside. In **Customize → Skills → + → Create skill → Upload a skill**, upload the ZIP. Under **Customize → Connectors**, add `https://mcp.socialseal.co/mcp` as a custom connector and sign in. Your Claude account needs custom skills and code execution enabled. [Claude skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [SocialSeal connector](https://app.socialseal.co/docs/mcp-connector) |
| skills.sh | Once this skill is in the public collection, run `npx skills add OpenSealAI/agent-skills --skill creator-vet`. Connect SocialSeal separately in the host where you installed the skill. [Skills CLI](https://www.skills.sh/docs/cli) |
| OpenSealAI plugin | Once the released bundle includes this skill, in Claude Code run `/plugin marketplace add OpenSealAI/agent-skills` followed by `/plugin install socialseal-agent-skills@socialseal-skills`. Authorise the bundled SocialSeal connector with `/mcp`. [SocialSeal agent skills](https://github.com/OpenSealAI/agent-skills) |
| ChatGPT | Select the SocialSeal plugin or connector in ChatGPT and paste the example prompt. Automatic skill discovery depends on the installed bundle. A host with the skill can also work from a SocialSeal export supplied in the chat. [SocialSeal for agents](https://www.socialseal.com/for-agents/) |

Live results require a connected SocialSeal account with access to the workspace and requested search actions. For an export, give the skill the query, platform, market, language, capture time, handle, rank and public post URL. Add dated view snapshots if you want to check what happened after week one.

## Try it with the shortlist in front of you

> Vet TikTok creators @cclaireyoung, @cranberriesmakemehappy and @jellyhaeni for travel eSIMs sold to US travellers. Start with “best eSIM for Japan” in English. Show the rank, capture date and post link for each match. Who else is worth watching, and which posts have repeat search evidence after a week?

To try file mode, paste the excerpt below and ask the skill to use these rows as its evidence. This is a SocialSeal capture of **“best eSIM for Japan” on US TikTok, 2 December 2026 at 05:21 UTC**. The ranks belong to that capture. The public video links are included in the rows.

```csv
keyword,platform,region,language,search_timestamp,rank,author_handle,video_url,published_at
best eSIM for Japan,tiktok,US,en,2026-12-02T05:21:02.868Z,1,cclaireyoung,https://www.tiktok.com/@cclaireyoung/video/7705847539383160077,2026-11-08T17:04:27Z
best eSIM for Japan,tiktok,US,en,2026-12-02T05:21:02.868Z,2,cranberriesmakemehappy,https://www.tiktok.com/@cranberriesmakemehappy/video/7652763861111639326,2026-06-18T15:52:25Z
best eSIM for Japan,tiktok,US,en,2026-12-02T05:21:02.868Z,4,jellyhaeni,https://www.tiktok.com/@jellyhaeni/video/7649229026611006741,2026-06-09T03:15:25Z
best eSIM for Japan,tiktok,US,en,2026-12-02T05:21:02.868Z,5,lifeofatw,https://www.tiktok.com/@lifeofatw/video/7695609729833340173,2026-10-12T02:56:31Z
```

The excerpt gives you three matches and one outside account to review. The single date supports rank and post-age observations. Repeat captures and dated view snapshots would answer the week-one question.

## Repeat the check where you sell

Growth fits one person running recurring checks. Start in one market, then rerun the shortlist with the wording buyers use in the next market. Growth Team suits teams tracking several markets together or running a larger set of searches on a schedule. Both plans can use the markets SocialSeal covers. Compare each market on its own terms and use the search quote to size recurring work. [SocialSeal plans](https://app.socialseal.co/settings/billing/plans)

## Licence and packaging

The skill is licensed under [MIT](LICENSE). Publish this folder as `skills/creator-vet/` in `OpenSealAI/agent-skills`. Replace the collection's abbreviated root `LICENSE` with the full MIT text and retain the copyright notice so GitHub and directories can identify the licence. Check GitHub's licence detection before submitting to awesome lists. `skills.sh` discovers skills from the public repo and lists installs through its own telemetry. [Skills CLI telemetry](https://www.skills.sh/docs/cli#telemetry)
