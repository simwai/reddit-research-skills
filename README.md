# Reddit Research Skills

A family of four agent skills for researching Reddit and, where a subreddit's rules allow it, answering in its threads. Each skill is a folder containing a `SKILL.md` file (plus a `skill.yaml` descriptor) that an agent reads and follows. The files are plain Markdown with YAML frontmatter, so they work with any agent setup that can load skill files.

Three of the skills are read-only research. The fourth is the only write path, and it is gated.

## The pipeline

The skills are designed to chain, and each one also works on its own:

1. **Pain mining** finds out what people actually criticise about a product or topic: complaint themes, rough frequencies, severity, and what users switched to.
2. **Prospect mining** takes those complaint and ask threads and names the people behind them, using only what each person publicly wrote about their own need. The output is a ranked list of candidate testers or leads for public, in-thread replies.
3. **Gold nuggets** is the deep read: full threads including comment trees, mined for the few finds that are worth more than a summary, such as concrete tricks, insider knowledge, unmet needs, and the exact phrasing users reach for.
4. **Outreach** turns research into replies. It is the only skill in the family that writes anything to Reddit, and it does so one thread at a time, behind the safety defaults listed below.

## The skills

| Skill | What it does |
| --- | --- |
| `reddit_pain_mining` | Researches what Reddit users criticise about a product or topic, grouped into themes with rough frequencies, severity grades and short verbatim quotes, plus what users switched to. For complaint and churn research that feeds positioning. |
| `reddit_prospect_mining` | Turns complaint and ask threads into a ranked list of candidate testers or leads for a named product, based only on what each person publicly stated they need. The feeder for public in-thread outreach, never for direct messages. |
| `reddit_gold_nuggets` | Deep-reads full Reddit threads including comment trees to extract the few high-value nuggets (concrete tricks, insider knowledge, unmet needs, exact user phrasing), each ranked with a verbatim quote and permalink. For deep research where the rare find matters more than the summary. |
| `reddit_outreach` | Answers qualifying Reddit threads with one individual, disclosed developer reply per thread, behind safe-default rules: subreddit self-promotion rules checked first, a style check on the final text, human approval of every draft before posting, and no direct messages ever. |

## Using a skill

1. Copy the skill folder into wherever your agent loads skills from, or point the agent at the folder.
2. Ask for the task in plain words, for example: "Mine the last 60 days of r/example for complaints about this product" or "Read these threads in full and extract the gold nuggets."
3. The agent reads the skill's `SKILL.md` and follows its method, its input list, and its output format.

The research skills need a way to read Reddit (a browser session works; a signed-in account sees more and hits fewer rate limits). Thread and comment URLs are always copied verbatim from the page, never guessed.

## Safety defaults in the outreach skill

These are defaults in the skill's method, not optional extras:

- A subreddit's self-promotion rules are checked before any draft is written. A subreddit that bans self-promotion is skipped, even when a thread fits perfectly.
- One individual reply per thread, written for that thread's actual question. No templates pasted across threads, no bulk posting.
- No direct messages and no mass chat messages, ever. Contact happens in public, inside the thread.
- Every reply discloses who is writing and why, including that the author is the developer of the product being mentioned.
- A human approves every draft before anything is posted. No exceptions.
- Product claims are limited to what the product actually does. No success promises.
- Every posted reply is logged with its thread, subreddit, date, final text, and outcome.

The prospect mining skill has its own hard boundary: candidates are recorded only with what they publicly stated themselves (username, thread link, their stated need, and the fit reason in their words). It never infers personal attributes, and it never produces a direct-message target list.

## Configuration

The skills carry no product, account, or project specifics in their files. Everything concrete is a runtime input, supplied in the request or in your agent's standing instructions:

- the product or topic under research
- the subreddits and the time window
- the disclosure text used in replies
- the style checker drafts are run through before approval
- the human who approves drafts before posting

## Where help is wanted

Concrete entry points for contributors (see
[CONTRIBUTING.md](CONTRIBUTING.md) for the process and the format
rules). The worked example under `examples/` shows the shape a
real run report should take.

- **A worked example from another domain than trading.** Run pain
  mining or gold nuggets on a topic outside finance (a developer
  tool, a game, a consumer app) and file it under `examples/`.
  The family is currently proven on one domain only.
- **Subreddit rule field notes.** The outreach rules check reads
  each subreddit's self-promotion rules at run time. Reports of
  rule wordings it misread, or of subreddits whose rules are
  stated somewhere other than the rules page, make the check
  more reliable.
- **Prospect mining fit rubric.** The ranking of candidates rests
  on the stated need and visible activity in the thread. Better
  fit signals, and cases where the ranking put the wrong person
  first, are wanted.
- **Runtime portability reports.** Which agent tool or runtime you
  ran a skill with, and any step that assumed something your
  runtime does not provide. Portability failures are bugs.
- **Disclosure patterns in other languages.** The outreach skill
  discloses in the reply, in the language of the thread. Careful
  translations of the disclosure patterns, checked by a speaker
  of that language, extend where the skill can be used honestly.

## License

MIT. See [LICENSE](LICENSE).
