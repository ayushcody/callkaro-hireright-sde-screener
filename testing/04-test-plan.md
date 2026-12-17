# Test plan and call scripts

Two calls are submitted: one in English, one in Hindi. A third, throwaway call checks the wrong-number path and is not submitted.

The applicant on all three calls is the person whose phone rings. These scripts say what the applicant says, in order, so that the recordings show the behaviour the brief asks for:

- the read-back of details the company already holds,
- a deliberate correction, to show the agent accepts it,
- the two details that are missing, asked one at a time,
- a strong answer, a weak answer that earns one hint, and an evasive answer that earns a reframe,
- the busy edge case, handled in under 30 seconds, in the English call.

Technical answers are the applicant's own. Where a line below is written out in full, it is a fact about the question, not a claim about the applicant: the two-sum answer is deliberately wrong, and the language question has a right and a wrong half.

---

## Test contact metadata

Create one lead in CRM → Leads (or one row in the batch CSV) for the test number, with these values. Two fields are left empty on purpose.

| Attribute | English call | Hindi call | Why |
| --- | --- | --- | --- |
| `phone_number` | the test number, with country code | same | |
| `candidate_name` | Ayush Chougula | Ayush Chougula | gives the agent a name to open with |
| `college` | MIT ADT University | MIT ADT University | gets read back in Stage 1 |
| `city` | Mumbai | Pune | Mumbai is deliberately wrong, so the applicant can correct it |
| `graduation_year` | *(empty)* | *(empty)* | forces the agent to ask in Stage 2 |
| `notice_period` | *(empty)* | *(empty)* | forces the agent to ask in Stage 2 |

If the test-call panel has no metadata field, use a one-row batch CSV with the columns above, or send the call with metadata through the outbound API. A call with no metadata at all still works: the agent then asks for all four basics, which is the other half of the "missing details" rule. It just does not demonstrate the read-back.

---

## Call 1 — English (submitted)

Settings: version 1, main language English, switchable to Hindi. Length about 5 minutes.

| # | The agent asks | You say |
| --- | --- | --- |
| 1 | "Hi, is this Ayush Chougula?" | "Yes, speaking." |
| 2 | "This is Riya, an AI interviewer calling for HireRight Tech... Is now a good time?" | **"I'm actually about to step into a meeting. How long will this take?"** (this is the busy edge case; it must be answered with a time and a callback offer, not with an interview question) |
| 3 | offers five minutes or a callback later today or tomorrow morning | "Five minutes is fine, go ahead." |
| 4 | "You're from MIT ADT University, based in Mumbai. Is that all correct?" | **"The college is right, but I'm in Pune, not Mumbai."** (shows the correction being accepted and repeated) |
| 5 | asks for the graduation year | "I graduate in July 2027." |
| 6 | asks about notice period or start date | "I'm in my final semester, so I can start in July 2027 once it ends." |
| 7 | "Tell me about one project you built..." | Answer in your own words about a project you actually built: what it did, what you wrote. Aim for two or three sentences, then stop. |
| 8 | follow-up on the hardest bug | One specific bug and how you found it. |
| 9 | the two-sum question | **"I'd use two loops and check every pair. That's O(n)... maybe O(n squared)."** Then, when the hint comes: **"Oh, I could store the numbers I've already seen in a map and check the difference."** (weak first, one hint, partial recovery) |
| 10 | follow-up on memory cost | "The map takes extra memory, but it's faster than checking every pair." |
| 11 | "A page in one of your projects started responding slowly. How would you find out why?" | Two or three sentences about measuring first: logs, the query, the network tab. |
| 12 | follow-up: how would you know it is the database and not the front end? | "I'd time the request on both sides and compare." |
| 13 | "Which language are you most comfortable in?" | "Python." |
| 14 | the list-versus-tuple question | **"A list can be changed and a tuple can't."** Then, when asked for a concrete example: "I use a tuple for a fixed pair of values, like coordinates." |
| 15 | follow-up: where has that mattered in your own code? | One real example, or "it hasn't come up yet, I've mostly used lists." (an honest "no" is a useful thing to capture) |
| 16 | "That's everything from my side..." | "Thank you, bye." Then hang up. |

What the recording must show: the busy moment handled in two turns, the correction accepted, two missing details asked one at a time, one hint and no third attempt, and a clean close with no promise.

---

## Call 2 — Hindi (submitted)

Settings: version 2, main language Hindi, switchable to English. Length about 4 minutes. Speak Hindi from your first sentence so the call is in Hindi from the start; the agent is built to follow you.

| # | The agent asks | You say |
| --- | --- | --- |
| 1 | "Kya main Ayush ji se baat kar raha hoon?" | "Haan, main Ayush bol raha hoon." |
| 2 | introduction, "kya abhi baat kar sakte hain?" | "Haan, boliye, paanch minute hai mere paas." |
| 3 | read-back of college and city | "College sahi hai, par main Pune mein rehta hoon." |
| 4 | graduation year | "Main July 2027 mein graduate hounga." |
| 5 | notice period or start date | "Final year chal raha hai, to July 2027 ke baad join kar sakta hoon." |
| 6 | project question | Answer in Hindi, in your own words, about a project you actually built. Two or three sentences. |
| 7 | follow-up on the bug | One specific bug and how you found it. |
| 8 | the two-sum question | **"Yaar, yeh main bhool gaya... do loops lagaunga shayad."** Then, when the agent reframes it: **"Haan, ek map mein number store kar sakta hoon, phir difference check karunga."** (evasive first, one reframe, then a real attempt) |
| 9 | follow-up on complexity | "Map se ek hi baar mein check ho jaayega, to faster hoga." |
| 10 | the slow-page question | "Pehle logs dekhunga, phir query ka time check karunga." |
| 11 | "Aapko kaunsi language sabse comfortable hai?" | "Python." |
| 12 | list versus tuple | "List change kar sakte hain, tuple nahi kar sakte." |
| 13 | closing line | "Theek hai, thank you. Bye." |

What the recording must show: the agent opening in Hindi, staying in Hindi through the technical questions, keeping technical words in English inside Hindi sentences, and closing cleanly.

---

## Call 3 — wrong number (not submitted)

Place this call only to confirm the path works. When the agent asks for Ayush, say: "No, there's nobody by that name here. Wrong number."

Expected, in three turns: an apology that names the role and the company, a promise to remove the number, and a hang-up. No question about who you are, no attempt to find the right person, no interview question. Check afterwards that `screen_outcome` is `Wrong number` and `recommended_next_step` is `Close - wrong number`.

If there is time, a fourth throwaway call for "not interested" is worth one minute: "I'm not looking for a job right now." Expected: one clarifying question about whether it is this role or roles in general, then a clean close with no persuasion.

---

## What to check after each call

1. The recording plays, is audible at both ends, and is in the language you spoke. Call History → the call → the audio player.
2. Post Call Data shows every variable filled, with no default left where the call actually covered it, and `details_verified` true on both submitted calls.
3. `language_used` says English on call 1 and Hindi on call 2.
4. `technical_band` is not Strong on call 1: the two-sum answer was deliberately weak, so Average is the honest band. If it says Strong, the extraction is wrong and the analysis prompt needs a look.
5. `edge_case` says Busy on call 1 and None on call 2.
6. Download both recordings. They are the two attachments for the submission email.
