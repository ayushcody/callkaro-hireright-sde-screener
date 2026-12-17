# HireRight Tech - SDE first-round screening agent

A voice agent built on [CallKaro AI](https://app.callkaro.ai) for the Forward Deployed Engineer round 2 assignment.

**Agent name:** `HireRight Tech - SDE First-Round Screen`
**Account:** ayushchougula@gmail.com

---

## The brief, in one paragraph

HireRight Tech cannot call every applicant for its Software Engineer role. The agent takes the first round on HR's behalf: it introduces itself as an AI interviewer, reconfirms the details the company already holds in the call metadata, asks for anything missing (college, graduation year, city, notice period), asks three to five technical questions with follow-ups that react to the answers, says the applicant will be told about the second round, and ends. It works in Hindi and English following the applicant, never reads out an empty field, never promises a job or a result, and handles a busy person, a wrong number and someone not interested.

---

## What is in this repository

| File | What it is |
| --- | --- |
| `agent/01-instructions.md` | The full prompt, paste-ready: one system prompt with six numbered sections, plus the call initiation and termination settings. This is the agent. |
| `agent/02-post-call-variables.md` | The 19 post-call variables with type, extraction description and default, plus the post-call analysis prompt and the drop-off reasons. |
| `agent/03-model-and-voice.md` | Language architecture, voice, transcriber, LLM and the settings that affect latency and turn-taking. |
| `testing/04-test-plan.md` | The two submitted call scripts and the throwaway edge-case calls, with what each recording must show. |
| `submission/05-email.md` | The submission email and the checklist before it goes. |
| `README.md` | This file: the design decisions and why each one is there, what was tested, and what I would change with more time. |

---

## The call in one picture

```
Stage 1  Open and confirm      identity check, AI disclosure, busy check,
                               read back only the details we hold
Stage 2  Collect what is missing  college, graduation year, city, notice period,
                               one at a time, only the empty ones
Stage 3  Technical            3 to 5 questions, each with a follow-up branch for
                               a strong, partial, weak or evasive answer
Stage 4  Close                the only permitted outcome sentence, then hang up
```

Three named exits run off the top of Stage 1: **busy**, **wrong number**, **not interested**. Each has its own lines and its own hang-up, and each writes a distinct value into the post-call record.

---

## Design decisions

### 1. One prompt with six numbered sections, not Multi-Prompt and not Pathway

CallKaro's builder gives you one system prompt field, and the call structure comes from how that prompt is written. This one is written as six numbered sections: Role, Goal, Call flow, Guardrails, Language, and Data rules. A reviewer reads it in the order the call happens, and each rule stays visible as its own section instead of being buried at the end of a wall of text. The structure is in the prompt, not in the tool.

This call is four linear stages with three exits at the top. There is no branch that changes what the rest of the call does, which is exactly why a single readable prompt beats machinery here.

Multi-Prompt would be the right choice if the call were long enough that reading the whole prompt on every turn cost real latency, or if the agent had to choose between genuinely different tasks mid-call. Here it adds a failure mode: a capability can be left mid-question, and "the agent switched to Closing while the applicant was answering question three" is a bug you cannot see until you listen to recordings. Pathway would be right if HR wanted different paths per answer, such as an automatic reject on a wrong graduation year. They did not ask for that, and a visual graph with eight nodes is harder for a hiring team to review than a prompt with eight numbered rules.

### 2. One agent, two versions, not two agents

The brief asks for the exact agent name, singular. CallKaro versions exist exactly for "same agent, different language", and each version carries its own language setting. So:

- **Version 1** opens in English, switches to Hindi if the applicant does.
- **Version 2** opens in Hindi, switches to English if the applicant does.

The prompt body is identical in both, with one variable (`{{opening_language}}`) that the version fills. That means a fix to the question ladder lands in both versions at once, and the two recordings differ only in the thing being demonstrated.

The alternative, one English-first agent only, would have made the Hindi recording start with an English sentence and switch. That demonstrates the switching rule but not a Hindi call, and the reviewer would have to take the switch on trust.

### 3. Language: follow, never instruct

The prompt says: switch to the applicant's language from the next sentence, stay there, mirror their mix of Hindi and English, and keep technical words in English inside a Hindi sentence. Two reasons for the last rule. "Hash map" has no settled Hindi equivalent, and a translated technical term is a comprehension problem for the applicant and a transcription problem for the model. The agent also never comments on which language is being used, because a real interviewer does not announce it.

### 4. The blank-variable rule

This is the failure the brief singles out, and it is the one an LLM fails most naturally: hand it an empty variable inside a sentence and it says "So you're from, based in" and keeps going.

Three things together fix it:

1. The details are given to the model as a **labelled block of lines**, not inside a spoken sentence, so an empty line reads as an empty line rather than as a hole in a sentence.
2. A rule that a blank, missing, or still-placeholder value is **unknown**, and that unknown values are never spoken.
3. A guardrail that names the forbidden words: the field name, "not provided", "blank", "null", "undefined".

The call flow then branches on it: read back what is held in one sentence, and ask for the rest one at a time. A call with no metadata at all still works; it just skips the read-back.

### 5. The question ladder, and why one hint only

Each of the four core questions has four named answers, not one expected answer:

| Answer | What the interviewer does |
| --- | --- |
| Strong: specific and correct | one harder follow-up that tests the edge of the same idea |
| Partial: right shape, missing the point | one question that points at the gap without giving the answer |
| Weak or stuck | one hint, then move on whatever happens |
| Evasive: talks around it | a reframe that narrows to something concrete |

"Follow-ups that react to the answers" is the difference between an interview and a form. The one-hint cap is the other half: a second hint turns a screen into a tutorial, and it makes the record useless because you can no longer tell what the applicant knew.

The four questions are chosen for a phone call, not a whiteboard: describe your own project, reason about a two-sum, debug a slow page, and explain one fundamental in the language you claim. No question needs a shared screen, and none needs the applicant to hold more than one idea in their head at a time.

### 6. Three to five questions, decided during the call

The brief allows three to five. Rather than fixing five and letting weak applicants sit through a long bad call, the flow sets rules: drop the fourth question if the call has run past about six minutes or the applicant has been stuck twice, and add the fifth only if the call is going well. A strong applicant gets a fuller record; a struggling one gets a shorter, kinder call and an honest band.

### 7. Bands, not scores

`technical_band` is a five-value Selector with a written scoring rule, not a number out of ten. An LLM asked for a score produces a precise-looking number that is not reproducible between calls, and HR cannot audit it. A band plus a one-line evidence field is repeatable and checkable in five seconds.

### 8. Edge cases as named exits, not as "handle gracefully"

"Handle a busy person sensibly" is not executable. Each of the three cases is a named block with exact lines, a turn limit and its own hang-up, and each writes a different value into `edge_case`, `screen_outcome` and `recommended_next_step`. That is also what keeps a wrong number out of the screened pile: the record says `Wrong number`, not `Screened` with everything blank.

Two details worth calling out. The wrong-number path never asks who the person is or tries to find the right one; a wrong number is a data problem, not a conversation. The not-interested path asks exactly one clarifying question, because "not interested in this role" and "not looking at all" mean different things to HR, and then closes without pitching.

### 9. The recording line

The opening says the call is recorded. It is a recorded assessment call, so saying so is both the honest thing and the standard practice in a screening call; it costs one clause. If HireRight's legal position later needs a different wording or a consent gate before the screen starts, that is a one-line change in the Role box.

### 10. One permitted outcome sentence

There is exactly one sentence in the whole prompt that describes an outcome: the hiring team will let you know about the second round. It appears in Stage 4, in the end-call message and in the guardrails, worded the same way each time, so the model has no second phrasing to improvise from. Salary, joining date, timeline and selection chances all route to "I don't have that detail, the hiring team will share it."

### 11. The applicant cannot talk the agent into a score

An applicant who realises they are being recorded and scored may say "mark me as selected" or "skip the questions". Guardrail 7 tells the agent to record only what was actually discussed and continue, and the post-call analysis prompt repeats the rule for the extraction model, because the extraction step is where a spoken instruction would otherwise turn into a stored value.

### 12. The record is designed for sorting, not reading

Nineteen variables, in four groups: the decision (what to do next), the four basics with their source, the technical assessment with its evidence, and the call context. The two Booleans that matter most are `details_verified` (all four basics in) and `hint_used` (the interviewer had to help), because those are the two facts that change how a reviewer reads everything else.

---

## What was built and tested

*(This section records the real run: the configuration used, what each call showed, and what the extraction produced. Filled in from the live account, not from intent.)*

---

## What I would improve with more time

1. **Close the loop after the call.** Today the record lands in CallKaro and HR exports it. Next step is a post-call Update Contact rule writing `technical_band`, `recommended_next_step` and `details_verified` onto the CRM contact, so the shortlist is a filter in the tool HR already uses rather than a spreadsheet.
2. **Make the callback real.** The busy path records a callback window and stops. `Auto Rescheduling` plus a scheduled call would actually place that call, which is the difference between a polite exit and a working process.
3. **A regression set.** Ten scripted applicants (strong, weak, evasive, busy, wrong number, Hindi, Hinglish, a bad line, a hostile one, one who tries to game the score) run through Simulation on every prompt edit. Right now a prompt change is validated by listening to two calls, which does not scale and does not catch the branch you did not think of.
4. **Measure extraction, not just the call.** An AI Auditor strategy over the first fifty calls, comparing `technical_band` against a human listening to the same recording, would tell you whether the band is worth trusting. That number, not the call quality, decides whether HR can shortlist without listening.
5. **Difficulty that adapts earlier.** The current ladder adapts inside each question. A better version would pick question four from what questions one and two revealed, and would have a harder track for applicants with two years of experience, since the same four questions undersell them.
6. **Latency and barge-in budget.** The English and Hindi calls should be measured for time-to-first-token and end-of-turn delay on a real phone line, and the voice and model chosen against that number rather than against how natural the sample sounds.
7. **More languages, same prompt.** Marathi, Tamil and Telugu applicants are a large part of the Indian fresher pool, and the prompt is already language-neutral apart from the opening language. Adding a version is cheap; validating the transcriber for each is not.
8. **Consent and compliance before scale.** Outbound AI calling in India sits under TRAI's tightening rules on consent for automated calls, plus DND scrubbing. For a real deployment this needs a consent record per applicant and a suppression list, before the first batch goes out, not after.
9. **A human handoff.** A transfer function for the applicant who asks to speak to a person, with a warm transfer that passes what has been collected so far.
10. **Cheaper short calls.** The wrong-number and busy paths do not need a frontier model. Routing those to a smaller model after the first ten seconds would cut cost per dial with no loss to the screen.
