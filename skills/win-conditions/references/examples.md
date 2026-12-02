# Worked examples

All names and companies here are invented.

## 1. A build request (transform, with gaps)

**Original:** "Build me a dashboard for our support team with ticket counts by
category, a line chart of response times, filters for date range and agent, and
export to CSV. Use React and make it look clean."

**What was holding it back:** It lists features without saying what the support
team needs to be able to do with them (trap 3). It names nobody as the person
looking at the dashboard (trap 4). "Use React" may be a real limit or a habit, and
the prompt does not say which (trap 5).

**The Win Conditions version:**

```
Context: [SITUATION: what goes wrong today without this? For example, the team
finds slow tickets only at the weekly review]. Support data lives in [SOURCE:
system or file path].

Outcome: The support lead can see, before the daily standup, which tickets are at
risk of breaching the response target and who is overloaded, without opening the
ticketing system.

Who it serves: [WHO: the person who will open this every morning, and what they
do with what they see].

Intent: Catch problems the same day instead of at the weekly review.

Real constraints: [STACK: is React required by the existing app, or a preference?]

Done when: The support lead can name today's three riskiest tickets from the
first screen in under a minute.

Preferences: Clean, uncluttered look. The request asked for category counts, a
response-time trend, date and agent filters and CSV export. Keep the ones that
serve the outcome and say which you dropped and why.
```

The skill then asks structured questions to fill the four gaps, includes the
answers, and delivers the rewrite.

## 2. A prompt left alone

**Original:** "Write a Python function that validates an IBAN per ISO 13616,
returning True or False, with unit tests for the country lengths in the attached
table."

**Response:** "I'd leave this as it is. The standard is the requirement, tests
check the output, and there is no diagnosis left to do. It would help to add where
the function will live and which Python version it targets."

## 3. A sound prompt, patched

**Original:** "Priya runs a twelve-person bakery wholesale business and just lost
her largest cafe account over late deliveries. She has a meeting Thursday with her
two drivers, who feel blamed. Help her prepare so the drivers leave the meeting
owning the fix. Must be a one-page agenda with five sections."

**Response:** "The outcome, the person and the stakes are already clear, so I
changed one thing. 'One page, five sections' is a format preference. It would stop
the model from suggesting, say, a single question that opens the meeting. I moved
it to Preferences and left the rest untouched."

## 4. An outcome that is still a guess

**Original:** "I think we need a better onboarding email sequence because
activation is down. Probably five emails over two weeks?"

**Response:** "I'm not rewriting this yet. 'Activation is down' is the symptom,
and email is one of several possible causes. Do you know where new users stall? If
you don't, the first prompt should ask for that, and the email prompt can follow
once you know."
