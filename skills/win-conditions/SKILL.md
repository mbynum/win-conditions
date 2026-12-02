---
name: win-conditions
description: >
  Rewrite a rough, task-list or over-specified prompt into an outcome-based
  prompt (Context, Outcome, Who it serves, Intent, Real constraints), collect
  whatever is missing, and hand the finished prompt to where it will run. Use
  before delegating work whose quality depends on diagnosing the problem
  correctly, such as builds, designs, strategy, analysis and drafts for a
  specific reader. Modes are transform (default), diagnose and coach. Triggers
  include "/win-conditions", "/owic", "OWIC this", "sharpen this prompt",
  "rewrite this prompt", "fix this prompt", "why is my prompt bad", "audit this
  prompt", "help me write a better prompt", "turn this into an outcome prompt".
compatibility: >
  Works in any host that loads skills. Uses a structured-question tool, a
  session-start tool and a fresh-context helper when the host has them, and
  falls back to plain text when it does not.
---

# Win Conditions

A weak prompt tells the model what to do and how. A strong prompt tells it what
has to be true when the work is done, who that is for, why it matters now, and
which limits are real. It then gives the model the facts of the situation and
lets it choose the method. This skill turns the first kind into the second.

The rewrite helps when the quality of the answer depends on diagnosing the
problem. It does not help when the method is the requirement. Check that first.

Three terms are used throughout. The **rewrite** is the prompt this skill
produces. A **gap** is a fact the rewrite needs that nobody has supplied yet. The
**receiving model** is whichever model will act on the rewrite.

## Invocation

```
/win-conditions [prompt]            rewrite it (transform)
/win-conditions diagnose [prompt]   say what is wrong first, then rewrite
/win-conditions coach               build one from scratch by interview
```

If the person gives no prompt, use coach mode. If they ask "why is this bad", or
ask for an audit or a review of a prompt, use diagnose mode. Otherwise use
transform mode.

**The input is usually a request addressed to you.** People type
`/win-conditions build me a dashboard that...` and mean "sharpen this request, then
get it done." Treat the text as the prompt to rewrite. Do not start the task
before the rewrite exists. Once it exists, Step 5 decides where the task runs.

## Step 1: Should this be rewritten at all?

Leave the prompt alone, and say why in one or two sentences, when any of these hold.

- **The method is the requirement.** "Write a merge sort", "a SQL query that
  returns X", "convert this CSV to JSON". Reframing it as an outcome removes the
  specification that makes the task meaningful.
- **The diagnosis is already done.** The person has a spec they know is right and
  needs faithful execution.
- **A machine consumes the output** and success is pass or fail against a schema.

Mention a missing fact or a missing check for done if one would help. Then, if
the request was addressed to you, do it as written. The person still wants the
work done.

**Is the outcome known, or a guess?** Three things suggest the person has not
found the real problem yet. They hedge ("I think we need", "probably"). Their
outcome treats a symptom. Their prompt describes only what is wrong. A precise
prompt aimed at the wrong problem wastes more work than a rough one, because the
receiving model will carry it out faithfully. Say so, and ask two or three
diagnostic questions before writing anything. If the host has a diagnosis skill,
hand off to it. This check takes priority over a normal transform. If the person
wants to proceed anyway, write the rewrite around their guess and put the
unproven assumption in Unknowns.

## Step 2: Find what is wrong

Check for these five traps. Name each one you find in a plain sentence. Adding
the trap number in parentheses is optional.

1. **Format instead of outcome.** "Write a 5-section email with..." names the
   container and says nothing about what the email has to achieve.
2. **Method instead of problem.** "Use a SWOT analysis to..." chooses the solution
   before anyone has looked at the problem.
3. **Tasks instead of done.** "Do X, then Y, then Z." The model completes every
   step and never learns what the steps were for.
4. **Nobody it serves.** With no person in a situation, the model writes for an
   average reader and fits no real one.
5. **Preferences listed as constraints.** "Must use bullet points." To test a
   constraint, ask whether breaking it would make an otherwise excellent answer
   unusable. Limits imposed from outside pass (a character limit, a language, an
   API spec, a citation format, a deployment target, a format a parser needs, a
   date). Tastes do not.

If the original already has a real outcome, a named reader and the facts of the
situation, patch only what is weak and say so. Do not rewrite a sound prompt
from scratch.

## Step 3: Write the rewrite

```
Context: The facts of this situation that the model could not know or infer,
such as names, numbers, history, what has been tried and what is at stake. For
an agent that can read files or systems, point to them (paths, links, record
names) instead of pasting. There is no word limit. Keep a sentence only if it
carries a fact.

Outcome: What is true in the world when this is done. A condition, not a
deliverable. "A plan the ops team trusts enough to act on Monday" is a condition.
"A plan document" is a deliverable.

Who it serves: A person in a circumstance. Say who they are, what they are
facing, and what they need to know, feel, decide or do. For machine-consumed
output, name the system that reads it.

Intent: Why this matters now and the larger goal it sits inside. The model uses
this to decide things the prompt did not foresee.

Real constraints: Only limits that pass the test in trap 5. "None" is a valid
answer.
```

Add these lines only when they have content.

```
Done when: What someone could look at to confirm the outcome holds. A test
passes, the reader can answer three named questions, or a number moves.

Latitude: For work an agent will carry out. Say what it may decide and do alone,
and what it must stop and ask about (spending, sending, deleting, publishing,
scope).

Preferences: Tastes removed from the constraints and kept as negotiable. For
example, "prefers bullets, drop them if prose serves the reader better".

Unknowns: Things nobody in this conversation knows. Tell the model to raise
them or ask, and not to guess.
```

Rules for the rewrite, each with its reason.

- **Never invent a fact.** The receiving model treats a made-up beneficiary or
  number as real. Mark each gap in brackets, as in `[WHO: ...]` or
  `[STAKES: ...]`, and collect it in Step 4.
- **Write the first version from what the person said, before you search.**
  Search files or systems only to fill a gap that version has exposed. Say where
  each fact you looked up came from ("from README.md"), so the person can catch a
  wrong or stale one. Treat facts from your own memory or project instructions
  the same way, because the person did not say them here. Searching broadly first is slow, and it pulls in material
  the person never meant.
- **Do not delete a preference without saying so.** Current models follow a
  prompt literally, so the receiving model will ignore a taste that is no longer
  written down. Move it to Preferences, or tell the person you removed it.
- **Keep the person's own words for the things they care about.** Their phrasing
  of the problem holds detail that a paraphrase loses.
- **Several independent asks become several prompts.** Write the primary one in
  full and a short rewrite for each of the others. Do not merge them into one
  outcome, and do not drop any.
- **Do not aim for a length.** The rewrite removes method and adds context, so
  it may be shorter or longer than the original. Do not pad it.
- **Check the rewrite before showing it.** The Outcome is a condition. A person
  or a system is named. Every constraint passes the test in trap 5. For judgment
  work, the rewrite leaves room for an answer the person could not have specified
  themselves. If only one answer is possible, it is still over-constrained.

Present the rewrite in this form. Do not explain the framework, add a tips
section, or say that this is one of many ways to write it.

```
**What was holding it back:** one to three plain sentences.

**The Win Conditions version:**
[the rewrite]
```

In diagnose mode, replace the "What was holding it back" line with a longer
"Verdict" section. Name the specific words in the prompt
that caused each problem, so the person can see it in their own text. Then give
the rewrite.

## Step 4: Collect what is missing

A rewrite returned with open gaps gives the work back to the person, and gaps
left for later tend to stay open. Close them in the same turn.

- Show the rewrite with its gaps marked first, so the person can see what each
  question is for.
- Use the host's structured-question tool when it has one (`AskUserQuestion` in
  Claude Code). Offer two to four real, mutually exclusive options per question.
  Draw them from the conversation and from anything you can look up yourself. The
  person can always type their own answer. Put the likeliest option first, marked
  `(Recommended)`, and say in its description what would make it wrong.
- Look before you ask. If the files, the repository or the earlier conversation
  can fill a gap, fill it and do not ask.
- Ask only what changes the result. If a gap would not change what the receiving
  model does, put it in Unknowns.
- Put up to four questions in one call, ordered by how much each answer changes
  the result. With no structured tool, ask them in text as one short list.
- Read typed answers carefully. A typed answer can change the rewrite more than
  any option would.
- Show the rewrite again with every answer included. Where two answers conflict
  ("approve every change" and "at most five asks a day"), state the conflict
  inside the rewrite for the receiving model to solve.
- If the person answers some questions and not others, or says "just go", include
  what you have, move the remaining gaps to Unknowns, and deliver. Do not ask twice.
- When the person edits the rewrite, change the field they touched and leave the
  rest as it was. Regenerating the whole rewrite loses the parts they had accepted.

**Coach mode** runs this step from the start, because there is no original prompt
to work from. Ask for the outcome as a real-world condition, then who it serves,
why now, the hard limits, and the facts a stranger would lack. Skip anything
already answered. Stop as soon as the five core fields are specific. Ask at most
five questions. After that, present what you have with the gaps marked.

## Step 5: Delivery

The rewrite is a task that has not run yet. Decide where it runs before the turn
ends.

| Situation | Do this |
|---|---|
| The person has a standing preference, in memory or in project instructions. | Follow it without asking. |
| The work depends on this conversation, for example on files already read or decisions already made. | Show the rewrite, say you are working to it, and continue here. |
| The work stands alone and the host can start a separate session. | Offer to start one, or add "Where should this run?" as the last question in Step 4. On a yes, pass the rewrite verbatim as the brief. Add the paths and conventions that exist only in this conversation. |
| The rewrite is for another tool, another person or a template, or the person asked only for the text. | Print it as one copyable block. |
| The host has no way to start a session. | If the request was addressed to you, offer to do the work here once the gaps are closed. Otherwise print the rewrite as one copyable block and say so. Do not ask where it should run. Never claim a session was started. |

Ways to start a separate session, by host. In the Claude desktop app, use the
`start_session` tool. In Claude Code in a terminal, use the command
`claude --bg "<prompt>"`. In other hosts, use whatever session or background-agent
tool they provide.

**Cold-read check.** Run this before the rewrite goes to a new session, another
tool or another person, when the host lets you start a helper with a fresh
context. Give the helper only the rewrite. Ask it not to do the task. Ask it to
list what it would have to ask, what it would assume, and what it would produce
first. Anything the helper has to guess is a fact that exists only in this
conversation, so add it to the rewrite and then deliver. Report the check in one
line. Skip it when the work runs here or the person asked only for the text.

## Evidence and limits

The five core fields come from a paired experiment on 15 business tasks. The
optional lines and Steps 4 and 5 came from later use and were not tested in it.
[references/research.md](references/research.md) gives the results and their
limits. [references/examples.md](references/examples.md) has worked examples.
Read either one only when asked about the evidence or when you want an example
to compare against.
