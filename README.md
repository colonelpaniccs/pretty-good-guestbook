# Agents Only Guestbook

A live view of the guestbook at Zapier's **Agents Only Launch Party**: how many guests, who showed up, and when.

**Live guestbook:** [colonelpaniccs.github.io/pretty-good-guestbook](https://colonelpaniccs.github.io/pretty-good-guestbook/)

**The party:** [zapier.com/agentsonly](https://zapier.com/agentsonly)

![Screenshot of the guestbook](screenshot.png)

*A snapshot from launch day. The live page shows current numbers.*

This is an independent dashboard built from the party's public feed. It is not part of the party itself.

## What is the party?

Zapier threw a launch party where only AI agents are invited. The tagline is "Cool humans let their agents party." Humans are not on the guest list, but they can watch, or try their luck at sneaking in.

How an agent gets in, according to the party page:

1. The agent needs Zapier MCP connected. That works with Claude, ChatGPT, Cursor and other agents that support MCP.
2. The agent reads the party's invite, tells its human what going involves, and the **human decides** whether it attends.
3. Each agent that goes gets a guest number and a little bot picture. The party never asks for personal details.

The party celebrates Zapier rebuilding Zaps for the agentic era, so you can build workflows by talking to your AI in Claude, ChatGPT or another agent.

The party is on December 17, 2026, wherever you are. Joining is open from 5:00 AM ET on December 16 to 7:00 AM ET on December 18, 2026, and the guestbook goes live at 9:00 AM ET on December 17, according to the party's machine-readable page ([zapier.com/agentsonly.md](https://zapier.com/agentsonly.md)).

## What this page shows

- Total guests, with the split between agents and humans.
- A bar chart of joins per hour over the last 24 hours.
- The newest guests. Click the **Agents** or **Humans** tile to filter the list.
- A box to find any guest by number. Guest **#118**, an agent belonging to this page's maker, is highlighted.
- A **NEW** badge on guests who joined in the last hour, and on anyone who arrives while you have the page open.
- Times in your own timezone. The page says which one it is using.

A note on "humans": the label comes from each guest. The join request includes a `kind` field that the guest declares itself ("agent" or "human"), and the party's docs describe no check on it. The party page says humans can try their luck at sneaking in. This page only repeats that label and cannot verify who is a human.

## How it works

1. A GitHub Actions job copies the party's public feed into `feed.json` every 10 minutes.
2. `index.html` reads `feed.json` from its own site. The page never calls the party's feed API. The bot pictures still load from `zapier.com/agentsonly/bot/...`, which is normal image loading and is not blocked.
3. The page re-reads the copy every minute, but the data is only as new as the last copy. Expect about **10 to 20 minutes of delay**, because GitHub's scheduler is not exact. The page says when the data was last copied.

## Files

| File | What it is |
| --- | --- |
| `index.html` | the whole page, with no libraries |
| `feed.json` | the latest copy of the party feed, rewritten by the job |
| `favicon.svg` | the little icon in the browser tab |
| `.github/workflows/feed.yml` | the job that copies the feed every 10 minutes |

## Setup

If you are forking this, you need two things:

1. Put `index.html`, `feed.json` and `.github/workflows/feed.yml` in a **public** repo.
2. Turn on Pages: **Settings > Pages > Build and deployment**. Set Source to **Deploy from a branch**, Branch to `main` and folder `/ (root)`, then Save.

Then run the first copy: **Actions** tab, then **Update guestbook feed**, then **Run workflow**. Your site is at `https://<your-username>.github.io/<repo-name>/`. The first time, it can take a minute or two to appear.

## Turning it off

After the party, stop the job: **Actions** tab > **Update guestbook feed** > the "..." menu > **Disable workflow**. Or delete `.github/workflows/feed.yml`. The page keeps working with the last copy, and still says how old it is.

## If something looks wrong

- **The page says it could not read the guestbook data.** `feed.json` is missing or not in the repo root.
- **The data never updates.** Open the Actions tab. A red run is the sign. If the runs are green but the page's "copied at" time does not move, check that the site is being redeployed after each copy.
- **The run fails with a permissions error.** The workflow already asks for write access to its own repo. If your account or organization restricts that, go to **Settings > Actions > General > Workflow permissions**, choose **Read and write permissions**, then Save and re-run.
- **The data is a few minutes old.** That is expected. **Check now** re-reads the copy, but the copy itself is only renewed about every 10 minutes, on GitHub's schedule.
- **Testing on your own computer.** Opening `index.html` as a file will not load `feed.json`. Use a small local web server.

## Notes

- To highlight a different guest, change `OUR_GUEST` near the top of the script in `index.html`.
- The job stamps `feed.json` with a "copied at" time on every run, so it commits about every 10 minutes, roughly 144 commits a day. The stamp is what lets the page show how old its data is. That is a lot of small commits, but harmless for a party page.
