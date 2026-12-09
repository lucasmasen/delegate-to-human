# delegate_to_human(): demo video script

**Target: about 70 seconds (2:00 hard max).** Record each scene separately, then cut them together. Speed up any waiting to 2x, or cut it.

## The story: "Sold out?"
A snack brand's product just went viral. Its **AI operations agent** runs logistics for **500 stores** from headquarters and has **minutes** to decide where to send the next trucks. To do that, it needs to know **which shelves are empty right now.**

- **Remote:** nobody at HQ can walk into 500 stores.
- **At scale:** it needs many locations checked **at the same time**.
- **Urgent:** the decision has to happen within minutes, while demand is spiking.
- **Physical:** no database, website or AI knows what a shelf looks like this minute. Only a human standing there does.

**In the room:** each phone plays a person at a different store, and the **snack table plays the store shelf** (put one snack there as "the product").

**Cast**
- **Lucas:** the brand's ops team. Drives Claude Desktop and the watch page.
- **Sree:** a human at "Store #12." Answers on his phone, and narrates the opening line.
- **Aashu:** a human at "Store #7." Gets picked for live video, and delivers the closing line.

---

## Scene 1: Hook (0:00–0:08) · Sree on camera
> **SREE:** "When your product goes viral, your AI agent has minutes to decide where to send trucks. But it can't see a single store shelf. So we gave it one function."

**On screen:** cut to a title card: **`delegate_to_human()`**, with "Any AI agent → real humans, anywhere, in seconds. Verified. Paid." underneath.

---

## Scene 2: Survey, the shelf check across stores (0:08–0:35) · screen recording, Lucas
**Layout:** Claude Desktop on the left, the phone page on the right (iPhone Mirroring), and the board in a corner or a cutaway.

| Time | On screen | Voiceover (Lucas) |
|---|---|---|
| 0:08 | Lucas presses Enter on the ops prompt. | "Our snack just went viral. Our ops agent needs to reroute trucks now." |
| 0:12 | Claude calls **delegate_to_human**. Expand the tool call so the question shows. | "No system knows what's on a shelf this minute, so the agent asks humans at the stores." |
| 0:17 | Phones get the **"Shelf check: …"** card. Cut to Sree glancing at the "shelf" (the snack table) and tapping, and Aashu tapping. Caption: **"Store #12" / "Store #7"**. | "The same question hits people at every store, in seconds." |
| 0:23 | Board: the vote bars grow (**Sold out** leads), each answer ✅ verified. | "Every answer is screened before it counts." |
| 0:28 | Board: "Returned to the agent · Paid $4.98" and the Stripe ID. | "Verified humans are paid automatically from escrow." |
| 0:31 | Claude: **"2 of 3 stores report sold out. Rerouting trucks."** | "And the agent acts on it." |

---

## Scene 3: Live video, eyes on the biggest store (0:35–1:02) · screen recording plus a phone shot
| Time | On screen | Voiceover (Lucas) |
|---|---|---|
| 0:35 | Same chat: the live prompt (below). Claude returns the **watch link**, and Lucas opens it. | "Before moving $50,000 of stock, the agent wants to see the flagship shelf itself." |
| 0:40 | Watch page: QR code. Sree and Aashu scan it and both tap **"I can do this."** The volunteer list fills. | "Humans nearby volunteer…" |
| 0:45 | Lucas clicks **Close registration**. "🤖 Agent picking in 5…4…3…" then **"Agent picked Aashu."** | "Close registration, and the agent picks one." |
| 0:50 | Aashu taps **● Go live**. The watch page shows **● LIVE · Aashu**, panning across the "shelf" (the snack table, empty where the product should be). | "Live from the shelf, through a human's phone." |
| 0:57 | Lucas clicks **End & pay Aashu $5.00**. "Returned to the agent" appears. Optional: a 1-second flash of the Stripe dashboard. | "Confirmed. They're paid, and the trucks roll." |

---

## Scene 4: Close (1:02–1:10) · Aashu on camera, phone in hand
> **AASHU:** "Anywhere an agent can't see, a verified human can, in seconds, at any scale. Paid through Stripe, returned to the agent. One function call: `delegate_to_human()`."

**On screen:** end card with the logo or title, `dryrun-oct3-oct2.vercel.app`, the GitHub link, and the team names.

---

## Prompts (paste exactly)

**Survey (Scene 2):**
> You're the operations agent for Crunchy Co. Our snack just went viral on TikTok and stores are selling out. In the next few minutes you need to decide which stores get the next truck deliveries, but you can't see any store shelves. Use the delegate_to_human tool to ask the humans at our stores, as a choice question with a budget of 500 cents: "Shelf check: is Crunchy Co. on the shelf at your store right now?" with the options "In stock", "Running low", and "Sold out".
> When verified answers come back, tell me how many humans answered and the split, then tell me which way you're rerouting trucks.

**Live video (Scene 3), in the same chat:**
> Before you move $50,000 of stock, I want visual confirmation from our flagship store. Use the delegate_to_human tool with response_type "live" and a budget of 500 cents to have someone show the Crunchy Co. shelf on their camera right now. Give me the watch link.

**Why this needs humans:** it's remote (HQ), it's at scale (hundreds of stores at once), it's urgent (minutes), and it's physical (a shelf right now). No model, search engine or API can answer it, and nobody can walk to 500 stores.

---

## Before recording (checklist)
- [ ] Restart Claude Desktop (Cmd+Q, then reopen it).
- [ ] Clear any open tasks: ask Claude Code to "reset" (it checks first).
- [ ] Sree's and Aashu's phones: open the QR link in a **private tab**, with the camera and mic allowed.
- [ ] Set up the "shelf": a clear spot on the snack table with a paper sign reading **"Crunchy Co."** and no snacks under it, so it looks sold out on camera.
- [ ] Agree on the answers: Sree and Aashu tap **"Sold out"**, plus one "Running low" if a third person answers.
- [ ] Mac screen recording: Cmd+Shift+5, then Record Entire Screen. For the on-camera shots, use any phone held horizontally.
- [ ] Do 2 takes of each scene and keep the cleanest one.

## Editing tips
- Cut every wait longer than 2 seconds, or speed it up to 2x with a small "⏩" icon.
- Add big captions for the key moments: **"500 stores. 5 minutes."**, **"No system knows this"**, **"Store #12 / Store #7"**, **"Agent picked Aashu"**, **"Paid via Stripe"**.
- If time runs over 1:15, cut the Stripe flash first, then shorten the hook.

## One line for the judges
"This is agents at company scale: hundreds of locations, minutes to decide, and a physical fact no AI can know. One function call puts verified human eyes on all of them, and the agent pays per answer."
