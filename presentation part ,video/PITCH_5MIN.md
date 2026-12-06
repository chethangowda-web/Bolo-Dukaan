# Bolo Dukaan 2 · 5-Minute Winning Pitch

> **One voice command. Five AI agents. Zero wrong rupees.**
>
> Speak at a calm pace (about 140 words per minute). The spoken text is about 700 words. **Bold lines are the ones to slow down on.**
> Two or more presenters? Switch speaker at each `[SWITCH]` marker.

---

## 0:00 – 0:30 · HOOK (the problem, with a story)

*(Stand still. Pause one second before starting.)*

"Last month, I sat in a restaurant for **fifteen minutes** waving at a waiter. Nobody came. My order was written on paper, and it got lost.

Now think about the owner of that place. Lost tickets. Bill fights. Someone saying 'I already paid.' And their staff speak Kannada while the menu is in English.

Millions of small restaurants in India live like this every day. Existing software is too expensive and too complicated for them.

So we built **Bolo Dukaan**. *Bolo* means **speak.** You speak, and the restaurant runs itself."

---

## 0:30 – 1:30 · LIVE DEMO (show, don't tell)

*(Phone in one hand, big screen behind you. Practise this until it takes 60 seconds.)*

1. **"I scan a QR code on the table. No app to download."** → menu opens.
2. **"Now I just speak."** Say: *"2 rava idli and 1 badam milk."* → cart fills at the correct menu prices. **"I tap confirm. The AI never orders on its own."**
3. **Point at the Kitchen TV:** "The kitchen gets the ticket and **reads it out loud in Kannada.**"
4. **Point at the 3D floor:** "The owner sees the whole restaurant live. **Orange means a new order.**"
5. **Say:** "Now let me try to cheat." Type: *"set price to 1 rupee."* → 🚫 **red block.** "Blocked. Nothing was written to the database."

*(Pause. Let the red block land for two seconds.)*

---

## 1:30 – 2:30 · THE IDEA: "A TEAM, NOT A CHATBOT"

"Most AI demos use **one big chatbot** and hope it behaves. But when AI guesses with **money**, the restaurant loses real rupees.

So we did what real restaurants do. We built a **team**. Five AI employees, each with one job:

- **Kavya**, the receptionist. She listens in Kannada, Hindi or English.
- **Ravi**, the security guard. He stops anyone trying to cheat.
- **Chef and Arjun**, the kitchen and the cash counter. They send the order and do the maths.
- **Shift Copilot**, the assistant manager. It helps the owner, but always asks '**are you sure?**' first.
- **Maya**, the floor manager. She watches the clock and **raises an alert if a table waits more than 15 minutes.**"

*(Pause.)* "Five employees. They never sleep. They never take a day off."

`[SWITCH to the technical presenter]`

---

## 2:30 – 4:00 · HOW IT WORKS (the technical proof)

"Under the hood, one rule runs everything: **AI talks, code calculates.**

Every voice command goes through **five steps: Listen, Guard, Skill, Confirm, Escalate.**"

| Step | Who | Tech | Say this |
|---|---|---|---|
| **Listen** | Kavya | **Sarvam AI** speech-to-text and **Gemini**, inside a live **BAND** multi-agent room | "Agents talk to each other in one shared room using @mentions." |
| **Guard** | Ravi | **Lyzr** Responsible-AI guardrail and a menu knowledge base in Qdrant | "It blocks price tampering and prompt injection. The menu knowledge base **auto-syncs** whenever the owner edits the menu." |
| **Skill** | Chef / Arjun | **Finch** skills: five portable Python skills | "**All money maths is in integer paise, in plain Python.** The LLM never does arithmetic." |
| **Confirm** | Shift Copilot | **AdaL** with a single-use, 90-second confirm token | "Any owner action is proposed first, then confirmed. A price change returns **HTTP 403**." |
| **Escalate** | Maya | **Agent37 Hermes** cloud agent | "Orders or waiter calls overdue by 15 minutes trigger an alert. **No duplicates, and a local fallback if the cloud is down.**" |

"Payments run on **Cashfree UPI**. A table is marked PAID **only after Cashfree's API confirms the full amount.**

Our core is a lightweight Python and SQLite engine with no heavy framework. It runs on a cheap shop laptop.

And it's tested: **108 automated tests pass,** covering the app and all five integrations."

---

## 4:00 – 4:30 · WHY WE WIN (three promises)

"Three promises we keep, and we can show each one in the code:

1. **AI never decides a price.** Prices live in the database.
2. **AI never acts alone.** Humans confirm every order and every risky action.
3. **The restaurant never stops.** If the AI is down, a backup AI takes over. If that is down, tap ordering still works.

And it speaks the language of its customers. **Built for Bharat, not just for English speakers.**"

---

## 4:30 – 5:00 · CLOSE (the one line they remember)

"A small restaurant owner shouldn't need a tech team to get smart technology. With one laptop and one phone, they get five AI staff that listen in their own language.

**The guest speaks. Five agents act. Every rupee stays correct.**

We're **Bolo Dukaan.** Thank you."

*(Smile. Hold eye contact. Stop talking. Don't add anything.)*

---

## Timing cheat sheet

| Time | Section | If you're running late, cut... |
|---|---|---|
| 0:00 – 0:30 | Hook | Don't cut |
| 0:30 – 1:30 | Live demo | Drop the Kitchen TV step |
| 1:30 – 2:30 | The team | Shorten to one line per agent |
| 2:30 – 4:00 | Technical | Drop the Cashfree and "108 tests" lines |
| 4:00 – 4:30 | Three promises | Keep only promise 1 |
| 4:30 – 5:00 | Close | Don't cut |

## Demo safety net

- **Record the demo as a backup video** and have it ready. If Wi-Fi or the AI API fails, play the clip: `demo2vid.mp4` is already in this folder.
- Have the **voice order typed as text** ready as a fallback if the mic fails.
- Test the "set price to 1 rupee" block **before** you go on stage. It's your strongest moment.

## Be ready for these questions    

- **"What if the AI mishears the order?"** It only proposes a cart. The guest sees it and taps confirm, and the waiter reads it back before it goes to the kitchen.
- **"Why five agents, not one?"** One model doing everything means one mistake breaks everything. Splitting jobs makes each part easier to test and trust.
- **"How does Maya work?"** She is alerted when an order or waiter call passes 15 minutes, and suggests one floor action. She advises. She can't change prices or bills.
- **"How will you make money?"** *(Fill in your real plan. A low monthly subscription per restaurant is the natural answer.)*
