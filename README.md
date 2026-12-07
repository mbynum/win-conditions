# Win Conditions

A skill for Claude, ChatGPT and Codex that rewrites a rough prompt so it states the outcome you want
and leaves the method open.

A weak prompt tells the model what to do and how to do it. A strong prompt says
what has to be true when the work is done, who it is for, why it matters now, and
which limits are real. It then gives the model the facts and lets it choose the
method. Win Conditions does that rewrite for you, asks for whatever is missing,
and sends the result to wherever it will run.

## What it does

Open a [ChatGPT chat with the skill selected](#chatgpt), use the Win Conditions
command in Claude, or type `$win-conditions` in [Codex](#codex). Give it the request
you were about to make.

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

### Claude Code

Win Conditions installs as a plugin, straight from this repository. Run these two
commands inside a Claude Code session:

```
/plugin marketplace add mbynum/win-conditions
/plugin install win-conditions@win-conditions
```

The first command tells Claude Code that this repository is a place to get plugins
from. The second installs the plugin from it. From a plain terminal, the same two
steps are:

```
claude plugin marketplace add mbynum/win-conditions
claude plugin install win-conditions@win-conditions
```

The skill then runs as `/win-conditions:win-conditions`.

Plugins from outside Anthropic's official directory do not update themselves by
default. To get the latest version, run:

```
claude plugin update win-conditions@win-conditions
```

### Claude apps (claude.ai and desktop)

1. Download
   [win-conditions-skill.zip](https://github.com/mbynum/win-conditions/releases/latest/download/win-conditions-skill.zip).
2. In Claude, open Customize, then Skills, then Upload skill, and choose the zip.

### ChatGPT

1. Download the released
   [win-conditions-skill.zip](https://github.com/mbynum/win-conditions/releases/latest/download/win-conditions-skill.zip).
2. In the ChatGPT sidebar, open **Plugins → Skills**. Choose **Add → Upload from your computer**
   and select the ZIP. Wait for **Skill uploaded**.
3. Under **Created by me**, open **More actions** for **win conditions** and choose **Chat**.
   This opens a fresh chat with the skill selected. Ask it to improve a rough prompt and
   give you the rewrite to copy. For example, try “Write a five-bullet email to a prospect
   after a product demo.”

If the upload option is missing, check
[ChatGPT skill availability and workspace settings](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).
You can also paste the [skill instructions](skills/win-conditions/SKILL.md) into a new chat
and ask ChatGPT to apply them to your rough prompt.

### Codex

1. Copy the skill into your personal Codex skills folder:

   ```
   git clone https://github.com/mbynum/win-conditions
   cp -R win-conditions/skills/win-conditions ~/.codex/skills/
   ```

   To install it for one project only, copy the folder into `.agents/skills/` at the
   top of that repository.
2. Start Codex and type `$win-conditions` followed by the request you were about to
   make. Restart Codex if the skill does not appear.

Codex has no multiple-choice question tool, so the questions arrive as a short text
list, and the rewrite comes back as text to run where you choose. Tested with Codex
CLI 0.163.0.

### Anything else that reads skills

Copy the `skills/win-conditions` folder into that tool's skills folder.

## How this differs from an automatic prompt improver

Tools such as
[claude-code-prompt-improver](https://github.com/severity1/claude-code-prompt-improver)
check every prompt you send and ask questions when one is vague. Win Conditions
runs only when you call it, before you hand off work that matters. It shows you the
rewritten prompt, built around the outcome and the person it serves, and it leaves
a prompt alone when a rewrite would not help. The two work well together.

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
