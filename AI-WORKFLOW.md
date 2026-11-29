# How I built this with Claude Code

I built the catalog with [Claude Code](https://www.anthropic.com/claude-code), Anthropic's agentic coding tool, as my pair programmer. I owned the direction, the decisions and every approval. Claude Code did most of the hands-on work: reading the code, writing it, building prototypes, checking deploys and writing documentation. This page shows what that looked like, with numbers taken from the two private Git histories.

## How I worked

- **Plan first, then build.** For anything with more than one step I had Claude Code explore the code and write a plan before touching a file. I read the plan, changed it when I disagreed, and only then let it start.
- **One step at a time.** Claude Code stopped after each step and reported what it had done and what it had checked. Nothing went to the live site until I said "next".
- **Decisions stayed with me.** When a choice was mine to make, Claude Code asked: whether to use the owner's real photos, whether to rewrite Git history, which of two readings of a request I meant. It gave a recommendation each time; I did not always take it.
- **Project notes in a `CLAUDE.md` file.** It holds the architecture, the working rules and the open items, and Claude Code reads it at the start of every session. It is kept out of the repository. Updating it was part of the work.
- **Measure, don't eyeball.** The useful checks were the ones that produced a number: page width at three phone sizes, tap-target heights, a clean install with two versions of npm, the build result for each commit.

## By the numbers

| | |
|---|---|
| Shopify theme pulled into Git | Sep 29, 2026, late afternoon |
| Catalog proof of concept committed | Sep 29, the same evening |
| Clean repository for the catalog | Sep 30 |
| Six prototypes shown to the owner | Sep 30, evening |
| Chosen design live | Sep 30, about 50 minutes after the prototypes went up |
| First tagged release | Oct 1, just after midnight |
| Commits across both repositories | 22 |
| Co-authored with Claude | 15 |
| Made by the admin when a product or setting was saved | 6 |
| Made by hand | 1 |

Dates are Pacific time. The Shopify store itself, and the import of its 239 products, were built before the first date in this table.

## What Claude Code produced

- A proof of concept of the catalog: the site, the admin and the deployment.
- Six working design prototypes, each with three screens, and a logo for each.
- The chosen design applied to the real site, with self-hosted fonts, a logo and favicons.
- An owner's guide in English and Chinese.
- 42 full-page screenshots of the prototypes, which is where the images in this repository come from.
- The first draft of this showcase, which I then reviewed.

## What went wrong, and how it was caught

The mistakes are the most useful part of this page.

| What happened | How it was caught |
|---|---|
| One prototype, Sea Glass, scrolled sideways on every phone screen. The screenshots looked fine because they only captured the visible width. | I asked whether the designs were good at phone size. Instead of answering from the screenshots, Claude Code measured page width at 320, 360 and 390 pixels and found the overflow. |
| The category menu was in alphabetical order, although the code comment said it followed the owner's order. | Claude Code noticed while writing the owner's guide, when a sentence about menu order did not match the live site. It reported the mismatch, and I asked for the fix. |
| An edit to the owner's guide replaced the wrong words: a search for "Empty" matched two unrelated sentences. | Claude Code read the tool's reply, saw the wrong sentences had changed, restored them and told me. |
| The owner's first name appeared in code comments, commit messages and a release tag. | I asked for a review. The files and the tag were fixed, and "the shop owner" became a written project rule. I chose not to rewrite the Git history of a private repository. |
| I suggested committing the prototype folder at the top of the repository so the live site would serve it to the owner. | Claude Code pointed out that the build publishes only one folder, moved the prototypes there, and marked them so search engines would skip them, all before anything was pushed. |

Two habits made these cheap to fix. Claude Code said plainly what it had not verified, such as how the site renders on a real phone or what the admin's buttons are called. And every deploy was confirmed twice: by the build result that Cloudflare reports to GitHub, and by loading the live pages.

## After the first release

The numbers above stop at the first release. In the day and a half after it, the owner asked for three changes and all three went live. This is the same count for that period, from the catalog's repository.

| | |
|---|---|
| Changes requested by the owner and shipped | 3, each through a pull request |
| Commits on the live branch | 36 |
| Made by the admin when a product or setting was saved | 22 |
| Co-authored with Claude | 6 |
| Merge commits (pull requests, and keeping the `dev` branch up to date) | 8 |
| Release tags added | 2 |

Two things changed in how I worked. Claude Code now works on a `dev` branch that builds to its own copy of the site, and nothing reaches the live site without a pull request that I review. And two rules were added along the way: a pull request never contains a product, and the live branch is tagged before every pull request.

What went wrong in that period, including a test product that ended up in a pull request: **[After launch →](AFTER-LAUNCH.md)**

### The two weeks after that

The same count from October 2 to October 16, when the owner filled the shop and the requests kept coming.

| | |
|---|---|
| Pull requests into the live branch | 10: six features and four fixes |
| Commits on the live branch | 265 |
| Made by the admin when a product or setting was saved | 206, of which 196 by the owner |
| Co-authored with Claude | 22 |
| Merge commits (pull requests, and keeping the `dev` branch up to date) | 35 |
| Release tags added | 10 |

Most of the commits are the owner's, which is the point of the admin: the owner added and edited 69 pieces from a phone without waiting for me. Each fix also left a lesson behind, from "a field left empty must never stop the build" to reading a build log, not just its result.

The features, and how the builds went from 20 minutes back to under one: **[Two more weeks →](MORE-CHANGES.md)**

### The six weeks after that

The same count from October 17 to November 28.

| | |
|---|---|
| Pull requests into the live branch | 7: five features, one clean-up and one fix |
| Commits on the live branch | 594 |
| Made by the admin when a product or setting was saved | 557, of which 555 by the owner |
| Co-authored with Claude | 18 |
| Merge commits (pull requests, and keeping the `dev` branch up to date) | 19 |
| Release tags added | 7 |

Almost every commit was the owner's: the shop grew from 69 pieces to 287, all saved from a phone. My work went into fewer, larger changes, including the reviews page and the About us page, each released in a single evening.

The reviews page and the About us page: **[Six more weeks →](REVIEWS-AND-ABOUT.md)**

## What I would tell another developer

- **Give it real reference material.** Three screenshots of the shop's own listings did more for the designs than any adjectives I could have written.
- **Ask for options, not an answer.** Six prototypes cost one evening, and the owner made a choice I would not have predicted.
- **Keep the approval step.** The pause before each push is where I caught the things that mattered to me and not to the code.

---

The source code and the shop's content are kept in a private repository. Back to the [README](README.md).
