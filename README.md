# creator-profile-teardown

Agent skill that dissects the best posts of one creator and extracts the formula that repeats in them.

Official skill of SocialLens (sociallens.dev). Get a free API key (250 free reads, no credit card): https://sociallens.dev/register

It runs on top of the official MCP server: https://github.com/sociallensapi/sociallens-mcp

## Where it fits

For a quick overview of an account, use social-profile-snapshot: https://github.com/sociallensapi/social-profile-snapshot

This skill goes deeper. The snapshot gives the portrait. The teardown takes the top posts of one creator and says what they have in common that the creator's typical posts do not, so someone else can adapt the pattern.

## What it does

Give your AI agent one account and the skill tells it how to:

- read the profile with `get_profile` and one page of posts with `get_profile_posts`
- clean the sample: pinned posts, reposts, collabs and posts under 72 hours old stay out
- build the creator's own baseline, the median of the page
- split the top posts (1.5x the baseline or more) from the typical posts
- set apart the reach spikes: posts whose views ran far ahead of the reactions. That is the line between a formula and luck
- compare the two groups on format, caption length and style, day and hour, and the counter that drives the top posts
- write the formula only from traits that repeat in the top posts and are mostly absent from the typical ones
- say "no clear formula in this sample" when that is what the data shows

Networks: TikTok, Instagram, YouTube, X, Threads and Facebook.

## Example

Real runs on public accounts, November 30, 2026. Hours are in UTC.

| Account | Network | Clean sample | Top posts | What the teardown found |
| --- | --- | --- | --- | --- |
| instagram | Instagram | 12 | 4 | Shorter captions (median of 81 characters against 277) and the 12:00 to 18:00 window (3 of 4 top posts against 3 of 8 typical) |
| nasa | Threads | 15 | 5 | Shorter captions (median of 117 characters against 234). No timing pattern |
| nasa | YouTube | 30 | 12, with 1 reach spike set apart | No trait cleared the bar. One lead: 7 of 11 top posts went out between 12:00 and 18:00, against 5 of 18 typical |
| nasa | X | 10 | 1 | No formula: fewer than 3 top posts. 7 reposts and 3 fresh posts left the sample |
| nasa | TikTok | 8 | 1 | No formula: fewer than 3 top posts. 1 pinned post and 1 collab left the sample |

Three of the five runs ended without a formula. The skill reports that instead of forcing a pattern.

## Install

1. Install and connect the MCP server. The steps for Claude Code, Cursor and other clients are in its README: https://github.com/sociallensapi/sociallens-mcp
2. Copy this folder into the skills folder of your agent. The folder must be named `creator-profile-teardown` and hold the `SKILL.md` file.

| Agent | All your projects | One project |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/creator-profile-teardown/` | `.claude/skills/creator-profile-teardown/` |
| Cursor | `~/.cursor/skills/creator-profile-teardown/` | `.cursor/skills/creator-profile-teardown/` |
| Codex | `~/.agents/skills/creator-profile-teardown/` | `.agents/skills/creator-profile-teardown/` |

Any other agent that reads `SKILL.md` files works the same way: put the folder where that agent looks for skills.

The API key stays in the config of the MCP server, in the `SOCIALLENS_API_KEY` environment variable. This skill holds no key and makes no HTTP call.

## Use

Ask your agent in plain language, with the handle of the account:

- "Tear down the content of HANDLE on Instagram. What is the formula of the top posts?"
- "What do the best videos of HANDLE on YouTube have in common? Hours in New York time."
- "I want to adapt what works for HANDLE on Threads. Run a teardown."

## What you get

A markdown report with:

- the sample, the baseline and how many posts each cleaning rule left out
- **The formula**: format, caption, timing and driver, each backed by its numbers, or a plain "no clear formula in this sample"
- **Habits** and **Leads**, kept apart from the formula
- **Top posts** with date, hour, metric and link
- **Reach spikes set apart**

## Cost

- 2 credits per teardown: one profile read and one page of posts.
- Facebook returns 3 posts per page, so a usable sample there takes about 7 pages. The agent asks first.
- A new account starts with 250 free reads.

## Scope

- One account on one network per teardown.
- Reddit, LinkedIn and Pinterest are not supported. Reddit posts belong to a community, LinkedIn posts come with the counters hidden and Pinterest posts come without dates.
- The format can be read on Instagram and Facebook (videos have views) and on TikTok (from the URL). On YouTube, X and Threads it cannot.
- Post dates carry the real hour, in UTC. Tell the agent the time zone of the audience.
- The sample is one page: 10 posts on TikTok, 12 on Instagram, 15 on Threads, 20 on X and 30 on YouTube. Small samples often end without a formula.
- A formula is a pattern observed in the sample, not proof of cause.
- The data has captions, titles, dates and counters. It does not have the video, the audio or the thumbnail.
- Public data only. No login to any social network.

## Works with the other skills

- Why did the audience love a top post? Run comment-mining on it: https://github.com/sociallensapi/comment-mining
- Was a post a real outlier? Run outlier-post-finder on the account: https://github.com/sociallensapi/outlier-post-finder

## Links

- MCP server: https://github.com/sociallensapi/sociallens-mcp
- Setup guide for the MCP server: https://sociallens.dev/blog/social-media-mcp-server-ai-agent-data

Full guide: https://sociallens.dev/blog/content-formula-any-creator-teardown

## License

MIT. See the LICENSE file.
