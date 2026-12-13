# Paint'n Pete booking pipeline — brief for KaiCalls

**For:** KaiCalls (Kai) owner / product  
**From:** Noah Kanwal, Paint'n Pete (St. Petersburg, FL)  
**Date:** 2 November 2026  
**Purpose:** Show how the live estimate pipeline is built, where Kai sits in it, and what we need Kai to do so the phone layer and the website calendar stay one chain. The technical map below only matters because of the day-to-day described next.

This is the system as it actually runs today, not the original sketch. Kai is the receptionist. The website is the calendar. Google Calendar + a Bookings sheet are the system of record for appointments. Kai should not invent a second booking path on the call.

---

## The day-to-day (why this brief exists)

**How it is supposed to work.** Someone in Pinellas or Hillsborough picks a time. That time is real. Their phone buzzes with the when and where. Noah’s phone buzzes with who and the address. He drives there. Kai is the receptionist when he cannot pick up — send the booking link, hang up — not a second calendar and not an estimator.

**What it actually looks like this week.** The calendar looks full and is mostly junk (California, Denver mailboxes, business-sale pitches, Miami). The four people Noah could have driven to after 1 November — April Vaden, Takashi Wickes, Dina, Alexandra Chamberlain — all cancelled. The site told them they were booked and that a confirmation text was coming. The text never came. The email did not even name the appointment. Noah only finds out who is a real local house by going name by name, because the book does not distinguish a Disston Heights address from a Denver mailbox.

**The failure is not “the form is down.”** A stranger can grab a slot, get promised a confirmation, hear nothing, and drop Paint'n Pete — while Noah still sees their name on Monday at 4:00 and plans the truck around it. That is the operator problem Kai’s SMS API is currently causing, and it is the reason four real estimates walked this week.

---

## 1. What we hired Kai to do

Paint'n Pete is a one-owner painting company. Noah cannot live on the phone and on a ladder at the same time. Kai answers **727-902-1986** when Noah cannot (overflow to the Kai number **762-316-2584**).

Kai’s job on an inbound call is exactly two paths:

| Path | Caller wants | Kai does | Kai does not |
|---|---|---|---|
| **A — Estimate** | A quote / walkthrough / to get on the calendar | Text the booking link to the number they are calling from, say a Paint'n Pete rep will be in touch within 24 hours after they book, hang up | Collect name, phone, address, rooms, budget, or a preferred afternoon. Do not create a calendar event. Do not quote a price. |
| **B — Something else** | Message, complaint, vendor, existing-job question | Take name, callback number, reason. Promise contact within one business day. Hang up | Transfer to voicemail. Send the booking link. Ask for a property address. Quote a price. |

The live greeting is:

> Hi, this is Kai with Paintin' Pete. Would you like to schedule an estimate or something else?

Spoken name: **Paintin' Pete** (PAYN-tin PEET). Written name: Paint'n Pete. Never “Paint and Pete,” “Peyton Pete,” or “Paint N Pete.”

Service area is **Pinellas and Hillsborough Counties only**. Out of area: do not send the link. “I don't want to waste your time — that's outside where we work.”

The saved booking link Kai texts is:

`https://www.kaicalls.com/l/ZRWyz1UI` → `https://www.paintnpete.com/contact`

That page is the only place a time gets reserved.

---

## 2. The design rule

**Kai does not book the appointment. The customer does, on the website, after the call (or instead of a call).**

That split is intentional:

- A phone call is a bad place to collect an address, pick among 30-minute afternoon slots, and get SMS consent in writing.
- The contact form already has live availability, holds the slot, writes the calendar, and records the lead.
- If Kai also “books” on the call, we get double-booked slots, missing addresses, and two sources of truth.

So the moment of truth is not “Kai said they are booked.” It is “the contact form claimed a slot.” Until that happens, they are a caller who was handed a link — not an appointment.

---

## 3. Customer journeys

### 3.1 They call (Kai’s path)

```
Caller → 727-902-1986
       → Noah if he can pick up
       → else 762 / Kai

Kai, estimate path:
  1. Send “Schedule an Estimate” text (saved link) to caller ID
  2. Say: link is on the way; once they book, a rep contacts them within 24 hours
  3. End the call
     (only ask for a number if there is no caller ID)

Customer:
  4. Opens paintnpete.com/contact
  5. Picks an open slot, enters name / phone / email / job address
  6. Sees “Thank you — you’re booked”
```

### 3.2 They never call (website-only)

Same form, no Kai conversation beforehand. This is now the majority of real Pinellas bookings. The pipeline must work for these people too — not only for callers who already got a Kai text.

### 3.3 After they book (not Kai’s job, but Kai is still the SMS pipe)

```
Slot is held on Google Calendar + Bookings sheet
Customer should get:
  - Confirmation text (from Kai’s 762 line, via SMS API) with a calendar link
  - Email from noah@paintnpete.com
Noah should get:
  - Staff text: name, address, email, callback, date/time
  - Email: [Paint'n Pete] New lead: {name}

Noah (or a rep) calls to confirm the visit.
Noah walks the house, writes the estimate.
When he publishes the estimate, a second Kai SMS goes out:
  “{First name}, your Paint'n Pete estimate is ready. Claim your client portal…”
```

Kai’s voice agent is done at step 3 of 3.1. Everything after that still uses Kai as the **SMS sender**, not as the receptionist.

---

## 4. What “booked” means in our systems

Estimate slots (America/New_York):

- Monday–Friday: 3:30, 4:00, 4:30, 5:00, 5:30, 6:00, 6:30 PM
- Saturday: 10:00 AM–3:30 PM, every 30 minutes
- Sunday: closed
- One booking per slot. First claim wins.

When a slot is claimed, three things happen together:

1. **Bookings tab** — date, time, name, phone, email, address, created timestamp  
2. **Google Calendar** (Noah’s Paint'n Pete calendar) — event titled `Estimate — {name}`, location = job address, description = phone / email / “Booked from paintnpete.com”, 30 minutes  
3. **Leads tab** — status `consultation booked`, source `website`

Taken slots are exposed to the website as JSON (`v: 2, taken: [{date, time}, …]`) so the form hides times that are already held.

**Kai should not create these calendar events.** If Kai starts writing Google Calendar, we will double-book against the form.

---

## 5. Technical pipeline (after Submit)

The contact form does two writes on purpose, in this order:

### Step 1 — Claim the slot (fast path)

Browser `POST /.netlify/functions/slots` with date, time, name, phone, email, address.

Netlify proxies that to our Google Apps Script web app as `{ action: "claim", … }`.

Apps Script:

- Rejects the slot if it is not offered that day, already taken, or blocked on the calendar
- Appends the Bookings row
- Creates the Calendar event
- Immediately calls KaiCalls `POST /api/v1/sms/send` twice:
  - **Customer confirmation** to the number on the form
  - **Staff alert** to 727-902-1986

We do this on claim so the time is held even if the slower form webhook is delayed. We do not wait for Netlify Forms.

### Step 2 — Record the lead (form webhook)

The same submit also posts to Netlify Forms. Netlify fires `submission-created`, which:

- Sends the **same two SMS** to KaiCalls (same idempotency keys as step 1, so they should not double-text)
- Forwards the payload to Apps Script `doPost`

Apps Script then:

- Writes the Leads row
- Sends the customer acknowledgment email
- Sends Noah the “New lead” email
- Attempts the same two SMS again (again idempotent)

```
paintnpete.com/contact
        │
        ├─ POST /slots  ──► Apps Script claim
        │                      ├─ Bookings row
        │                      ├─ Google Calendar event
        │                      ├─ SMS customer  ──► KaiCalls /sms/send
        │                      └─ SMS staff     ──► KaiCalls /sms/send
        │
        └─ Netlify Forms ──► submission-created
                               ├─ SMS customer  ──► KaiCalls (same Idempotency-Key)
                               ├─ SMS staff     ──► KaiCalls (same Idempotency-Key)
                               └─ POST Apps Script doPost
                                    ├─ Leads row
                                    ├─ Email customer
                                    ├─ Email Noah
                                    └─ SMS again (same keys)
```

Idempotency keys (so claim + webhook + doPost do not triple-text):

- Customer: `booking-{YYYY-MM-DD}-{h:mm AM/PM}-{last10 of phone}`
- Staff: `staff-booking-{same}`

Agent used as the From for SMS: Kai, `4cf219a6-8468-4f2f-b757-217918365ffd` (`from_agent_id`). Business: Paint'n Pete / `db4a5647-08ca-4cb9-b9e6-1bd232a02d75`.

---

## 6. Every SMS we send through Kai

| When | To | Body (intent) | Consent we have | Must send? |
|---|---|---|---|---|
| Estimate call | Caller ID | Saved link: “Schedule an Estimate: https://www.kaicalls.com/l/ZRWyz1UI” | They called us | Yes — this is Kai’s own send on Path A |
| Form submit | Customer | “Thank you for booking your estimate with Paint'n Pete! A representative will be in touch within one business day… Add to your calendar: {Google Calendar template URL}” | Website: they typed their mobile number, submitted the booking form. Hidden field `sms_opt_in=yes`. On-page copy: “We’ll text a booking confirmation to this number. Reply STOP to opt out.” | **Yes. This is the appointment.** |
| Form submit | 727-902-1986 (Noah) | “New estimate booking” + name, address, email, callback, when, calendar URL | Internal | Yes |
| Estimate published to portal | Customer | “{First}, your Paint'n Pete estimate is ready. Claim your client portal… Questions? Call 727-902-1986.” | Same booking consent + they hosted the walkthrough | Yes — this is how the quote is delivered |
| Escalation (voice) | Noah | Urgent / complaint / ASAP / price-pushback only | Internal | Yes, but only those three |

We are **not** asking Kai to send marketing blasts. These are transactional: you just booked; here is your time; here is your estimate.

---

## 7. Where the chain breaks today

This is the part we need Kai’s product to fix. Voice answering is not the failure. **First-contact transactional SMS is.**

### 7.1 `number_opted_out` on every website booking confirmation

KaiCalls `POST /api/v1/sms/send` returns **400**:

```json
{ "error": { "code": "number_opted_out", "message": "No SMS consent on this number." } }
```

That happens for customers who booked on the website and have **never had a Kai SMS thread**.

What actually delivered (KaiCalls message log, checked 2 Nov 2026):

- Last successful customer “Thank you for booking…” text: **29 Aug 2026** (Jason Hooper). He had **called Kai first** and already received the Schedule an Estimate link, so a conversation existed.
- Every later website-only booker: confirmation **never created**. No SMS conversation exists for those numbers.
- Staff “New estimate booking” texts to **727-902-1986 often do deliver**, because that number already has a thread.

Concrete rejects in Noah’s inbox (`[Paint'n Pete] Booking SMS failed (400)`):

| Booked | Customer | KaiCalls result |
|---|---|---|
| 16 Sep | Alexandra Chamberlain | `number_opted_out`, then `409 idempotency_conflict` on retry |
| 13 Oct | April Vaden | `number_opted_out` |
| 19 Oct | Takashi Wickes | `number_opted_out` |
| 21 Oct | Dina | `number_opted_out` |

Those four were real Pinellas houses. All four cancelled. The site had told them “you’re booked” and “you’ll get a confirmation text with a calendar link.” They did not. The email they got is a generic “thanks, I’ll come back to you” — it does not even name the date and time (that email copy is on us; we will fix it). The confirmation text is the thing they were promised and did not receive.

**Kai currently treats “no prior SMS conversation” as “opted out.”** Our form consent does not count. Callers who got the booking-link text can later get the confirmation. Website-only customers cannot. That is the opposite of how a calendar works.

Retries of a failed send with the same Idempotency-Key return **409 `idempotency_conflict`**. Our script treats any non-2xx as “SMS failed,” so a retry looks like a second failure even though nothing ever delivered. If the first attempt was a 400, 409 must not be treated as “already sent successfully.”

### 7.2 Quiet hours (`tcpa_violation`)

KaiCalls rejects outbound SMS outside **8:00 AM–9:00 PM ET** with `tcpa_violation`. There is no transactional / booking-confirmation bypass.

People book at night and on weekends. The slot is held. The confirmation sits on the floor until nobody sends it. We tried a homegrown morning queue and removed it — a contractor should not have to reinvent TCPA exceptions for “you just booked 4:00 PM Tuesday.”

Staff alerts to 727 have also been blocked after 9 PM with the same code.

### 7.3 False “no appointment booked” urgents

Kai’s voice path **intentionally does not book**. The appointment happens on the site minutes later. The old escalation rule *“Caller wanted an estimate or callback but no appointment was booked”* fired URGENT texts even when the client used the link and booked. We asked for that rule to stay **off**. The correct “someone booked” signal is our Apps Script email/SMS to Noah, not a post-call judgment that the calendar is empty.

Please keep these staff alerts only:

1. Caller needs work urgently / tomorrow / this week / ASAP  
2. Complaint or problem with work already completed  
3. Pushed for a price, did not book, or was unhappy at getting no price  

Do not re-add “wanted an estimate but no appointment.”

### 7.4 What still works

- Path A booking-link texts, in-window, to the number they called from  
- Staff booking alerts to 727, in-window, once a thread exists  
- Portal “estimate is ready” texts to numbers that already have a thread (e.g. family tests)  
- Voice two-path receptionist, when the live prompt matches the one in §1  

---

## 8. What we need from Kai (product)

These are the adjustments that would make Kai fit the pipeline instead of fighting it.

### Must-have

1. **Honor website booking consent for the confirmation text.**  
   If we `POST /api/v1/sms/send` with a US mobile, a booking message, and an idempotency key, after that person just submitted our form with SMS opt-in, **send it**. Do not require a prior Kai conversation.  
   Practical options (any one is enough):
   - a `transactional: true` or `consent: web_form` flag on `/sms/send`
   - treat first outbound to a new number as allowed when the agent is sending a booking confirmation / portal invite (STOP still honored)
   - create the conversation from our send instead of refusing it

2. **Transactional SMS 24/7** for booking confirmations and estimate-ready / portal invites. Quiet hours can stay on marketing and AI chatter. “You’re booked Tuesday at 4:00” is not marketing.

3. **Idempotency:**  
   - Same key + original request **accepted** → 200 (or 200 with `duplicate: true`)  
   - Same key + original request **rejected** (`number_opted_out`, `tcpa_violation`) → do not return 409 that our script might misread as success, and do not lock us out of a later successful send if consent is later granted  
   Today a 400 is stored under the key, then claim + webhook + doPost all get 409 and we still have no text on the customer’s phone.

4. **Leave calendar booking to us.** Do not have Kai create Google Calendar events for estimates. The contact form is the only writer.

### Should-have

5. **Close the loop on Path A leads.** When we successfully claim a slot for a number Kai already texted, we have no way to tell Kai “this caller booked.” A small inbound webhook or API we can call (`lead booked`, phone, datetime, address) would stop Kai from treating them as an open quote request. Until then, please do not nag Noah that the quote is unbooked if the only thing Kai did was send the link.

6. **Keep Path A as link-only.** Do not put intake back on the estimate call. Name, phone, address, and slot live on the form. If Kai starts interviewing again, people abandon the call and never reach the calendar.

7. **Keep pronunciation and no-price rules.** No ballpark. No contractor-license number. Out-of-area decline without sending the link.

### Nice-to-have

8. If `/sms/send` is rejected, return a body our Apps Script can branch on without scraping prose (`number_opted_out` vs `tcpa_violation` vs `idempotency_conflict` is already useful — please keep it stable).

9. Optional: when Path A sends the booking link, include a one-line “this is not your appointment yet — pick a time on the page” so the customer’s expectations match ours.

---

## 9. What we will keep doing on our side

Kai should not have to own these. We will:

- Fix the customer **email** so it names the date, time, and address (today it does not).
- Keep the form’s SMS opt-in copy and STOP language.
- Keep slot claim + calendar write in Apps Script.
- Call to confirm the visit once the text/email actually land.
- Tighten the public form so out-of-area / spam bookings are less likely to hold slots.
- Keep Noah’s staff alert at 727-902-1986 and lead email at **noah@paintnpete.com** (not the admin Gmail).

We would rather keep Kai on **voice + transactional SMS** than rip the phone off KaiCalls. The bottleneck is not the receptionist. It is that the receptionist’s SMS API will not text a new customer who just booked on our site.

---

## 10. Success looks like this

A stranger in St. Petersburg, who has never called or texted us:

1. Opens paintnpete.com/contact at 10:12 PM Saturday.  
2. Books Tuesday 4:00 PM.  
3. Within seconds, their phone gets a text from the 762 line: thanks, you’re booked Tuesday 4:00 PM, here’s a calendar link, reply STOP to opt out.  
4. Noah’s phone gets the staff booking text.  
5. Google Calendar shows `Estimate — {name}` at that address.  
6. If they had called Kai instead, they get the link on the call, then the same confirmation after they submit the form — not a second intake, not an urgent “they didn’t book” text, not a calendar event Kai created on its own.

Until step 3 works for website-only customers, the rest of the pipeline is a calendar full of people who never believed they had an appointment.

---

## 11. Contacts and identifiers (for the KaiCalls account)

| | |
|---|---|
| Company | Paint'n Pete |
| Owner / operator | Noah Kanwal |
| Customer phone (published) | 727-902-1986 |
| Kai / SMS From | 762-316-2584 |
| Booking page | https://www.paintnpete.com/contact |
| Saved textable | https://www.kaicalls.com/l/ZRWyz1UI |
| Agent | Kai · `4cf219a6-8468-4f2f-b757-217918365ffd` |
| Business | `db4a5647-08ca-4cb9-b9e6-1bd232a02d75` |
| SMS send | `POST https://www.kaicalls.com/api/v1/sms/send` |
| Staff / lead mail | noah@paintnpete.com |

Live voice prompt we want on the agent: `backoffice/03-leads/kai-agent-prompt.md` in the Paint'n Pete repo (greeting + inbound prompt). Happy to paste it again.

Questions on our side: Noah Kanwal, 727-902-1986 / noah@paintnpete.com.
