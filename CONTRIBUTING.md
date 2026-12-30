# Contributing

Thanks for helping make these skills more useful. They improve
through real runs, not through theory, so the most valuable
contributions come from people who actually ran a skill and can
show what happened.

## What helps most

- **Worked examples from real runs.** A short write-up of a run you
  did: the inputs you supplied, what the skill produced, and where
  it was wrong or incomplete. Real output beats a plausible method
  step. See `examples/` for the shape.
- **Edge-case reports.** Threads the method handled badly, subreddit
  rule wordings the rules check misread, comment trees that broke
  the reading discipline, frequency counts that misled. Name the
  case concretely.
- **Portability notes.** These skills are plain Markdown and should
  run under any agent runtime that loads skill files. If you ran
  one under a different runtime and a step assumed a tool or a
  behaviour your runtime does not have, report it. A step that only
  works in one setup is a bug.
- **Fixes to method steps.** A step that is ambiguous, in the wrong
  order, or produces output the next skill in the chain cannot use.

## How to propose a change

- Typo or wording fix: open a pull request directly.
- Anything bigger: open an issue first and describe the run or case
  behind the change. Method changes without a case behind them are
  hard to judge and usually stall.
- One change per pull request. Keep the diff limited to the skill
  or document the change is about.

## Format rules for skills

These are the rules list curators and runtimes check, and this repo
follows them:

- Standard `SKILL.md` frontmatter: a `name` matching the folder, and
  a `description` written in the third person that says what the
  skill does and when to use it.
- Skill body under roughly 500 lines. If a method outgrows that,
  split the detail into a referenced file instead of padding the
  main file.
- No absolute paths. Anything machine-specific or user-specific is
  a runtime input, listed in the skill's Inputs section.
- No personal data in any file: no real names, accounts, email
  addresses, or private project details.
- Generic examples only. Use placeholder products and placeholder
  subreddits in the skills themselves. Real runs belong in
  `examples/`, with personal details removed.

## How a change gets verified

- State in the pull request what exercised the change: a real run
  (with the output, or a link to a worked example) or a test run
  against known threads. "It reads better" is not verification for
  a method step.
- A change to a research skill should not change its output format
  without saying so; the skills chain, and prospect mining reads
  what pain mining writes.
- If a change cannot be exercised yet, say that plainly in the pull
  request instead of implying it was tested.

## The one hard line

Contributions may tighten the outreach safety defaults. They may
never loosen them. Concretely, no change will be accepted that
weakens any of these:

- the check of a subreddit's self-promotion rules before drafting
- the disclosure of who is posting and why, inside the reply
- the human approval of every draft before anything is posted
- the prohibitions on pitch direct messages, bulk or mass chat
  messages, and copy-paste comments across threads

Pull requests that loosen one of these will be closed with a link
to this section. Making the gates stricter, clearer, or easier to
follow is welcome.
