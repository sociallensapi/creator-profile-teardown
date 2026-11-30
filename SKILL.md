---
name: creator-profile-teardown
description: Dissect the best posts of one creator or brand account to extract the repeatable formula. Splits the recent posts into top posts and typical posts against the profile's own median, then compares the two groups on format, caption length and style, posting day and hour and the counter that drives them, and reports what the top posts share that the typical posts do not. Use when the user wants to know why the content of a creator works, what to copy from one account or the content formula of a creator. It says so when the sample shows no clear formula. For a quick overview use social-profile-snapshot first. Works through the sociallens-mcp server of SocialLens (sociallens.dev).
license: MIT
compatibility: Needs the sociallens-mcp MCP server connected (tools get_profile and get_profile_posts) and a SocialLens (sociallens.dev) API key.
---

# Creator profile teardown

For a quick overview use social-profile-snapshot. This skill goes deeper: it dissects one creator's best posts to extract the repeatable formula.

The snapshot is the entry point: https://github.com/sociallensapi/social-profile-snapshot. It gives the portrait of an account, with the audience, the posting frequency, the engagement rate, the best posts and a verdict. This skill does not repeat any of that. It starts where the snapshot stops: it takes the top posts of one creator, sets them against the creator's own typical posts and reports what the top posts have in common that the typical posts do not.

This is the official skill of SocialLens (sociallens.dev). It does not call any HTTP API and does not scrape pages. It tells you, the agent, how to use the tools of the `sociallens-mcp` server.

## Formula, not luck

Two rules keep the teardown from turning one lucky post into advice:

- **Top posts are measured against the profile's own median.** A top post is a post that beat the creator's own normal, not a big number in absolute terms.
- **A trait must repeat.** Something is part of the formula only when several top posts share it and the typical posts mostly do not. One viral post proves nothing, and a post that got views without reactions is set apart as a reach spike.

When the sample has no clear pattern, the report says so. Do not force a formula where the data shows none.

## Before you start

You need two tools from the `sociallens-mcp` server:

- `get_profile`: the public profile of the account. One read.
- `get_profile_posts`: one page of the recent posts of the account, each with its date and counters.

If these tools are not in your tool list, stop and tell the user to connect the server first:

- MCP server: https://github.com/sociallensapi/sociallens-mcp
- Free API key (250 free reads, no credit card): https://sociallens.dev/register

When the tools are there but you are not sure the key works, call `check_api_key`. It is free.

## Inputs

Collect these before reading anything. Ask only for what is missing.

1. **The account.** One creator or brand, with its network and handle. A name without a handle is not enough: this skill does not search for accounts.
2. **The time zone.** Optional. The post dates come in UTC. If the user gives the time zone of the audience, convert the hours to it.

One teardown covers one account on one network. For the same creator on two networks, run it once per network and do not merge the samples.

## Cost

Tell the user the cost before you start.

- One `get_profile` call and one `get_profile_posts` call: 2 credits per teardown.
- Always send `limit=50` to `get_profile_posts`. The default of 10 trims the page and the read costs the same credit.
- On Facebook one page holds 3 posts. A usable sample there takes about 7 pages, 1 credit each. Ask before reading them.
- `check_api_key` is free and errors are not charged.

Example of a cost line: "One profile and one page of posts: 2 credits. OK to go?"

## What each network allows

Tested on November 30, 2026. The `count` field of the response gives the real page size.

| Network | Posts per page | Split metric | Format from the data | Hour in `published_at` | Teardown |
| --- | --- | --- | --- | --- | --- |
| TikTok | 10 | `views` | The URL has `/video/` or `/photo/` | Yes | Yes, on a small sample |
| Instagram | 12 | `likes` + `comments` | `views` not null is a video, `views` null is a photo | Yes | Yes |
| YouTube | 30 | `views` | None. A Short and a long video look the same | Yes | Yes |
| X | 20 | `views` | None | Yes | Yes. Reposts leave the sample |
| Threads | 15 | `likes` + `comments` + `shares` | None | Yes | Yes |
| Facebook | 3 | `likes` + `comments` + `shares` | `views` not null is a video or a reel | Yes | Yes, with more pages |
| Pinterest | 16 | None | None | No. `published_at` is null | No |
| Reddit | 24 | None | None | Yes | No |
| LinkedIn | 10 | None | None | Yes | No |

A counter that is null is not available on that network or post. It is never a zero. A counter that is 0 is a real zero.

## Workflow

### 1. Read the account

- Call `get_profile(platform, username)` and `get_profile_posts(platform, username, limit=50)`. The two calls can run in parallel.
- From the profile keep `nickname`, `followers`, `verified` and `private`. From the posts keep `posts`, `count`, `next_cursor` and `fetched_at`.
- **Check the handle.** `exists` false, a feed with 0 posts, or a follower count far too small for the creator usually mean the wrong handle. Stop and ask the user for the right one.
- `private` true means the posts are not public. Say so and stop.
- One page is the sample. Read another page only on Facebook, where `next_cursor` is not null, and only after the user accepted the extra credits.
- If the tool returns an error, relay its message (invalid key, no credits, source temporarily unavailable) and stop. Do not loop on retries.

### 2. Clean the sample

Use the same rules as the other official skills, and say in the report how many posts each rule left out.

- **Pinned posts.** A post that sits above a newer post in the feed is pinned. Keep it out and list it apart. It was chosen by the creator, not by recency.
- **Reposts on X.** Drop the posts whose caption starts with "RT @". Their numbers belong to another account.
- **Collabs.** On TikTok the URL carries the handle of the account that posted. A post with another handle is a collab. Keep it out.
- **Hidden likes.** When `likes_hidden` is true the counters of that post are not public. Keep it out.
- **Fresh posts.** A post published less than 72 hours before `fetched_at` is still collecting reactions. Keep it out.

What is left is the clean sample.

### 3. Build the creator's own baseline

- The interactions of a post are `likes` + `comments` + `shares`, counting only the counters that are not null on every post of the clean sample. Use the same set for every post.
- The split metric is `views` when every post of the clean sample has `views` (TikTok, YouTube, X). Otherwise it is the interactions, which put videos, photos and text on the same footing.
- The baseline is the median of the split metric over the clean sample. Also compute the median of the interactions, and the median of each counter.
- Use the median, not the average. One viral post drags the average up.

### 4. Split the top posts from the typical posts

- **Top posts:** the posts at 1.5x the baseline or more.
- **Typical posts:** every other post of the clean sample.
- **Reach spikes:** where the split metric is `views`, a top post whose interactions grew less than half as much as its views. If the views are at 6x the baseline and the interactions at 2x their own median, the views ran ahead of the audience. Set it apart. It is not evidence for the formula.
- The top posts that are not reach spikes are the evidence.
- With fewer than 3 posts of evidence, no formula can be claimed. Say so, show the top posts as leads and skip to step 7.

### 5. Dissect: what the top posts share that the typical posts do not

Compare the evidence with the typical posts on four things. Use only what the fields carry.

- **Format.** Video against photo or text, where the data tells them apart (see the table). Say which format holds the top posts.
- **Caption.** The length in characters of the `caption` (the title on YouTube), and what can be read in the text: a question mark, emojis, hashtags, the first line.
- **Day and hour.** From `published_at`, in UTC unless the user gave a time zone. Sort each post into weekday or weekend and into one of four windows: 00:00 to 06:00, 06:00 to 12:00, 12:00 to 18:00 and 18:00 to 24:00.
- **Driver.** For each post of the evidence, divide every counter by the median of the same counter. The counter with the highest result is the driver of that post. Report the most frequent driver.

The bar for a trait to enter the formula:

- At least 3 posts of the evidence have it.
- At least two thirds of the evidence has it.
- Fewer than half of the typical posts have it.

For the caption length, the bar is a median at least 1.5 times longer or shorter in the evidence than in the typical posts.

How to label what you find:

- **Formula.** A trait that clears the bar.
- **Habit.** A trait the top and the typical posts share, such as a creator who always uploads on the same day at the same hour. It is how the creator works, not what makes a post win.
- **Lead.** A trait that comes close to the bar. Report it with its numbers, never as part of the formula.

Never analyze what the data does not carry: the tone or sentiment of a hook, the thumbnail, the opening seconds of a video, the audio or the editing. The API returns the caption or title and the counters, not the video.

### 6. Write the formula

- One bullet per trait that cleared the bar, written as something to repeat and backed by its numbers.
- If no trait cleared the bar, write "No clear formula in this sample" and say what was tested.
- Say that every trait is a pattern observed in this sample, not a law.
- Present the formula as a pattern to adapt, not as text to copy word for word.

### 7. Chain to the next skill (optional)

- **Why did the audience love a top post?** Suggest the comment-mining skill on that post: https://github.com/sociallensapi/comment-mining
- **Was a post a real outlier?** Suggest the outlier-post-finder skill on the account. It checks each outlier against the follower count: https://github.com/sociallensapi/outlier-post-finder
- **No overview yet?** The social-profile-snapshot skill is the entry point: https://github.com/sociallensapi/social-profile-snapshot

Offer them as next steps. Do not run them unless the user asks.

## Report format

Write the report in markdown, in the language of the user.

```markdown
# Teardown: @HANDLE on NETWORK

**Account:** DISPLAY NAME, N followers, verified YES OR NO.
**Sample:** N posts from OLDEST DATE to NEWEST DATE. Left out: N pinned, N reposts, N collabs, N under 72 hours old.
**Baseline:** median of N SPLIT METRIC per post. N top posts at 1.5x or more, N typical posts, N reach spikes set apart.
**Confidence:** LOW, MEDIUM OR GOOD.

## The formula

- **Format:** WHAT TO REPEAT (N of N top posts against N of N typical posts)
- **Caption:** WHAT TO REPEAT (median of N characters in the top posts against N in the typical posts)
- **Timing:** WINDOW AND DAYS (N of N top posts against N of N typical posts)
- **Driver:** THE COUNTER THAT JUMPS IN THE TOP POSTS (N of N)

## Habits

- WHAT THE TOP AND THE TYPICAL POSTS SHARE

## Leads

- TRAIT THAT CAME CLOSE TO THE BAR, WITH ITS NUMBERS

## Top posts

| Post | Date and hour | Metric | Times the baseline | Link |
| --- | --- | --- | --- | --- |
| FIRST WORDS OF THE CAPTION | DATE AND HOUR | SPLIT METRIC: N | Nx | POST URL |

## Reach spikes set apart

| Post | Date | Views | Interactions | Link |
| --- | --- | --- | --- | --- |

## Next steps

- comment-mining on POST URL
- outlier-post-finder on @HANDLE
```

Rules for the report:

- When no formula can be claimed, replace "The formula" with "No clear formula in this sample" and one line with the reason.
- Leave out the "Habits", "Leads" and "Reach spikes set apart" sections when they are empty.
- Confidence: fewer than 10 posts in the clean sample is low, 10 to 19 is medium, 20 or more is good.
- State the time zone of the hours.
- Do not repeat the snapshot: no posting frequency, no engagement rate and no verdict here.

## Scope

- The teardown runs on TikTok, Instagram, YouTube, X, Threads and Facebook.
- On Reddit the handle is a subreddit and the posts belong to the community, by many authors. In the test every post of the page was under 72 hours old. There is no creator formula to extract there.
- On LinkedIn the posts come with the counters hidden, so there is no baseline.
- On Pinterest the post list needs the URL of a board and comes without dates. There is no timing and no way to tell fresh or pinned posts apart.
- The format can be read from the data on Instagram and Facebook (by `views`) and on TikTok (by the URL). On YouTube, X and Threads it cannot.
- The hours in `published_at` are real on the six supported networks. They come in UTC, so a window means little until it is converted to the time zone of the audience.
- The sample is one page: 10 posts on TikTok, 12 on Instagram, 15 on Threads, 20 on X and 30 on YouTube. After cleaning, the top group is often too small for a formula. The report says so and does not guess.
- A formula is what repeats in this sample. It is not proof of cause, and it can change with the next page of posts.
- The data carries captions, titles, dates and counters. It does not carry the video, the audio or the thumbnail.
- Public data only. The tools need no login to any network and see nothing private.
- Use only fields that exist in the tool responses. For a post: `id`, `url`, `caption`, `published_at`, `likes`, `views`, `comments`, `shares`, `saves` and `likes_hidden`. For a profile: `nickname`, `followers`, `verified` and `private`.
