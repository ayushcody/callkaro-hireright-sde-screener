# Model, voice and language configuration

This is the build sheet for the settings outside the prompt. The prompt decides what the agent says; these decide whether it is heard, understood and quick enough on a phone line.

---

## Versions

One agent, two versions. The brief asks for one agent name; versions are how the platform models "same agent, different language", and each version carries its own language setting.

| | Version 1 | Version 2 |
| --- | --- | --- |
| Name | English | Hindi |
| Main language | English | Hindi |
| Opens with | "Hi, is this ..." in English | "Kya main ..." in Hindi |
| Switchable language | Hindi | English |
| Used for | the English recording | the Hindi recording |

Both versions use the same prompt body. The only difference inside the prompt is `{{opening_language}}`, which the version fills with `English` or `Hindi`. A change to the question ladder is made once and applies to both.

## Switch Agent Language

Configured identically on both versions, mirrored:

| Field | Version 1 (English) | Version 2 (Hindi) |
| --- | --- | --- |
| Languages | Hindi | English |
| When to switch | The applicant answers in Hindi, or uses two or more Hindi words in a row, or asks to continue in Hindi. | The applicant answers in English, or uses two or more English words in a row, or asks to continue in English. |
| Message type while switching | None | None |
| Start message after switch | Dynamic | Dynamic |

Nothing is said about the switch itself. An interviewer who announces "I will now speak Hindi" sounds like a machine, and the applicant already knows which language they chose.

The "two or more words in a row" rule exists because a single borrowed word ("okay", "actually", "project") is normal Hinglish and is not a request to change language. Two in a row, or a full clause, is.

## Voice

| Setting | Value | Why |
| --- | --- | --- |
| Provider | ElevenLabs | Their own docs put it first for Hindi, English and Tamil, and it has the break-time control that makes a list of confirmations sound human. |
| Voice | A female Indian English voice that also speaks Hindi | The same voice has to carry both languages; a voice that only speaks English would make the Hindi version sound translated. |
| Voice speed | Slightly below default | Applicants repeat themselves when an interviewer reads a technical question fast. |
| Stability / similarity | Mid | High stability flattens the tone; low makes the interviewer sound amused at the wrong moment. |

## Transcriber

| Version | Provider | Language | Why |
| --- | --- | --- | --- |
| 1 (English) | Deepgram | English | Their docs put it first for English accuracy, which matters for technical terms in the answers. |
| 2 (Hindi) | Sarvam | Hindi | Built for Indian languages and handles Hinglish without being told which language is coming. |

Keywords to add on both: `hash map`, `two sum`, `tuple`, `closure`, `pointer`, `reference`, `API`, `SQL`, `Git`, `Python`, `Java`, `JavaScript`, `TypeScript`, `C++`, `MIT ADT`. These are the words a transcriber most often mangles, and a mangled technical term produces a wrong score, not just a wrong transcript.

If version 1 struggles when the applicant switches to Hindi, the fallback is Sarvam on both versions. English accuracy drops slightly, but the switch keeps working, and a broken switch in the English recording is worse than a slightly worse transcript.

## LLM

| Setting | Value | Why |
| --- | --- | --- |
| Primary model | CallKaro's in-house `arjuna-2.5` | Built for low-latency voice; the whole call is a turn-taking problem, and a slow model makes the applicant talk over it. |
| Temperature | 0.2 to 0.3 | The interviewer has to be consistent: the same weak answer should get the same follow-up on every call. Creativity is a defect here. |
| Post-call model | `callkaro/krishna-2.5` | Their recommendation for extraction, and the post-call step is where accuracy matters most. |
| Filler | Off | "Let me check that for you" is right for a support agent and wrong for an interviewer. |

## Call settings

| Setting | Value | Why |
| --- | --- | --- |
| Call initiation | Agent initiates naturally | The agent needs to open with the identity check, not wait for the applicant to speak. |
| Initial delay | 2 seconds | Long enough that the applicant hears "hello" first, short enough not to feel dead. |
| Allow initial message interruption | ON | If the applicant says "who is this", the agent has to stop and answer. |
| Noise cancellation | ON, Callkaro strategy, strength 0.8 | Most of these calls are taken on a mobile in a hostel, a train or a street. |
| Background noise | OFF | A fake call-centre hum in a one-to-one interview is uncanny. |
| Auto rescheduling | OFF | The busy path records a callback window in the post-call record; the agent does not silently book calls. |
| Follow-up memory | OFF | Each screen is a first conversation with that applicant; carrying context between calls would leak one round into the next. |
| Time limit | 480 seconds | The flow targets five minutes, with a rule to drop a question after six. Eight minutes is the hard stop that stops a looping call from running up a bill. |
| End call message | the Stage 4 closing sentence | The platform ends the call when it speaks this message, so the prompt and the platform agree on what "finished" means. |
| End Call function | enabled | Belt and braces for the three edge-case exits, which end the call without reaching Stage 4. |

## What is deliberately not configured

- **No knowledge base.** The brief gives the agent four facts and a role; anything else it does not know, it says it does not know. A knowledge base would invite it to answer salary questions from a document nobody checked.
- **No transfer to a human.** The brief is a screen, and a screen that transfers is a screen that never finishes. This is the first thing I would add for a real client, not for this assignment.
- **No WhatsApp follow-up.** Tempting (a summary to the applicant), but it is a new channel with its own consent question and the brief does not ask for it.
