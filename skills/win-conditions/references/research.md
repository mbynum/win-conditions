# Evidence behind Win Conditions

Read this when someone asks what the framework rests on. It reports one small
experiment and lists that experiment's limits.

## The experiment (March 2026)

- The author wrote 15 paired business tasks in five categories (application
  design, business strategy, content, process design, team direction), three per
  category. Each task had two prompts for the same situation. The imperative
  prompt prescribed format, method and a task list. The outcome prompt gave
  context, outcome, who it serves, intent and real constraints.
- One Claude model produced both responses for every task. A Claude judge scored
  each pair against criteria written per task. The outcome response won 14 of 15,
  with an average margin of 35.5 points on a 100-point scale.
- The same judge scored the same responses a second time and picked the same
  winner in all 15.
- Five judges from other model families (StepFun, DeepSeek, MiniMax, Moonshot,
  OpenAI) scored the same 15 pairs. The outcome response won between 13 and 15 of
  the 15, depending on the judge. All seven judging passes agreed on 13 of the 15
  cases.

## What that does and does not show

- Model judges from six families preferred the outcome-prompted response in at
  least 13 of 15 tasks. That supports using outcome prompts for work where the
  answer depends on diagnosing the problem.
- The other model families judged the responses and did not write them. The
  experiment does not show how those models respond to outcome prompts.
- No person scored the responses. Model judges may favor the kind of answer
  models like to write.
- Fifteen cases is a small sample, and the framework's author wrote them.
- Four of the 15 were control cases meant to favor the imperative prompt, with
  well-scoped, low-ambiguity work. The outcome prompt won three of them. It lost
  on a CRUD feature, where the outcome response commented on the task and never
  produced a design. That loss looks like a badly written outcome prompt. It does
  not establish where the framework stops working, and nobody has re-run it.
- The skill's rule to leave a prompt alone when the method is the requirement is
  therefore a judgment call. The experiment did not measure it.
- Nobody has repeated the experiment on newer models.

## Later additions, untested

The optional lines (Done when, Latitude, Preferences, Unknowns), the step that
collects gaps, the cold-read check and the delivery step came from daily use of
the skill with agentic coding tools. The experiment did not test them.

## Earlier versions of the idea

Stating the outcome and leaving the method open is an old practice. Declarative
programming asks for the rows you want and leaves the database to decide how to
fetch them. Military doctrine calls it commander's intent. Management has
objectives and key results, and design has "how might we" questions. Win
Conditions applies the same practice to prompts.
