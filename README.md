# Win Conditions

A skill for Claude that rewrites a rough prompt so it states the outcome you want
and leaves the method open.

A weak prompt tells the model what to do and how to do it. A strong prompt says
what has to be true when the work is done, who it is for, why it matters now, and
which limits are real. It then gives the model the facts and lets it choose the
method. Win Conditions does that rewrite for you, asks for whatever is missing,
and sends the result to wherever it will run.

## What it does

Type `/win-conditions` followed by the request you were about to make.

1. It checks whether the request should be rewritten at all. It leaves "write a
   merge sort" alone.
2. It names what was holding the prompt back, in a sentence or two.
3. It rewrites the prompt as five lines, which are Context, Outcome, Who it
   serves, Intent and Real constraints.
4. It asks you for anything it could not know. Where the host supports them, the
   questions are multiple choice.
5. It delivers the rewrite. It continues with the work, starts a separate session
   with the rewrite as its brief, or gives you the text to take elsewhere.

There are three modes. `transform` is the default. `diagnose` explains what is
wrong before rewriting. `coach` builds a prompt from nothing by interview.

## Install

Claude Code:

```
/plugin marketplace add mbynum/win-conditions
/plugin install win-conditions@win-conditions
```

The skill then runs as `/win-conditions:win-conditions`.

Claude apps (claude.ai and desktop): zip the `skills/win-conditions` folder and
add it under Customize, Skills, Upload skill.

Anything else that reads skills: copy `skills/win-conditions` into its skills
folder.

## Example

Before:

> Build me a dashboard for our support team with ticket counts by category, a line
> chart of response times, filters for date range and agent, and export to CSV.

After, once the questions are answered:

> **Context:** The team finds slow tickets only at the Friday review. By then the
> customer has chased twice in most cases. Ticket data is in the helpdesk export
> at `data/tickets.csv`.
> **Outcome:** The support lead can see, before the daily standup, which tickets
> are at risk of breaching the response target and who is overloaded.
> **Who it serves:** Dana, the support lead, who opens it at 8:45 with ten minutes
> before standup.
> **Intent:** Catch problems the same day instead of at the weekly review.
> **Real constraints:** Must run inside the existing React admin app.
> **Done when:** Dana can name today's three riskiest tickets from the first screen
> in under a minute.

More in [examples](skills/win-conditions/references/examples.md).

## Does it work?

In one experiment, a Claude model answered 15 business tasks twice, once from a
task-list prompt and once from an outcome prompt. Model judges from six model
families scored each pair. The outcome version won between 13 and 15 of the 15,
depending on the judge. The sample is small, no person scored the answers, and
nobody has repeated it on newer models. The
[evidence page](skills/win-conditions/references/research.md) says what the
experiment shows and what it does not.
