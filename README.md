## Pedro José Vargas Caro

Five seasons in 5-star hotels, four of them with Oracle OPERA open in front of me every day. Now I build the software that side of the desk needs.

I am looking for a **fully remote role in implementation, onboarding or technical support**, at a company building software for hotels.

---

### What I build

**[pms-migration-check](https://github.com/PEDROVC9/pms-migration-check)** — checks a hotel's reservation export *before* it is imported into a new property management system.

The checks are not theoretical. They are the failures that reach the front desk a fortnight after a migration: a room sold twice on the same night, an arrival that moved by a month because nothing in the file said whether `03/04` meant March or April, a returning guest split into two profiles so their history is gone. I know what those cost because I was the one standing at the desk when they surfaced.

21 checks · 218 tests · Linux and Windows on every commit · no runtime dependencies

**[mews-property-check](https://github.com/PEDROVC9/mews-property-check)** — reads a live property out of the [Mews Connector API](https://docs.mews.com/connector-api) and reports what is going to cause trouble.

A property that is configured wrongly does not throw an error. It sells. A room category with nothing behind it takes bookings all summer and fails at the desk on the day of arrival; a rate derived from a base rate somebody switched off is still in the list, priced from nothing. Every check here is a thing that can be true while every API call returns 200.

Reading the property was the harder half: paging to the end of every collection, treating `429` as normal operation on a shared environment, and knowing that `401` means a token set has been reset rather than that the hotel is unreachable.

25 kinds of finding · 203 tests · runs against the public Mews demo property with no setup

**[rate-parity-check](https://github.com/PEDROVC9/rate-parity-check)** — compares what the OTAs charge for a hotel's rooms against what the hotel charges, and only calls it a breach when the two offers are the same product.

Most parity reports stop being read, because most of what they flag is not a breach: a prepaid room-only rate held up against a flexible bed-and-breakfast rate is two products at two prices. This one compares only when the stay date, room, occupancy, board basis, cancellation terms, minimum stay, currency and tax basis all agree, and names the attribute that stopped it when they do not. It also reports what no parity report mentions — the channel that displays a higher price and leaves you less, once commission is off.

21 kinds of finding · 332 tests · Linux and Windows on every commit · no runtime dependencies

**[direct-booking-check](https://github.com/PEDROVC9/direct-booking-check)** — reads a hotel's own website once and reports what is pushing its guests towards the OTAs.

An agency takes fifteen to twenty-five per cent of every room it sells. The hotel's own website takes none. What decides which of the two a guest ends up using is a handful of things nobody in the building owns: whether a search engine can tell the page is a hotel at all, whether a shared link arrives with a photograph or as a bare URL, whether the German version of the site competes with the English one instead of pointing at it, and which booking engine the guest actually lands in. The first real hotel site I pointed it at was loading two different booking engines on the same page — whichever one the guest reaches, half the record of how they got there is sitting in the other.

37 checks in five groups · 336 tests · Linux and Windows on every commit · one request, no crawling

**[hotel-copy-check](https://github.com/PEDROVC9/hotel-copy-check)** — reads a hotel's own website and reports how much of the writing would fit any hotel.

Take four hotel websites on the same stretch of coast, cut out the names and shuffle the paragraphs. Almost nobody could put them back. That is a selling problem before it is a writing one, and it is the thing this measures. Everything rests on one idea: an *anchor*, a token a reader could go and check — a figure, a place, a time, a way to ask something. A sentence with none is *portable*: lift it onto a competitor's site and nobody notices. What it does **not** do is claim to detect AI, and the README says so in its second line. No honest tool does. It measures how little the text says, which is why machine-made copy trips it — and so does copy a person wrote to a template, which reads exactly as badly and needs the same work.

31 checks in five groups · 241 tests · Linux and Windows on every commit · no runtime dependencies

**[meridiano-arnes](https://github.com/PEDROVC9/meridiano-arnes)** — a statistical validation harness: six rejection criteria, each with the tests that prove it measures what it claims to.

It publishes the method, not a result. The honest summary is that it rejected three of the four hypotheses it was built to test, and that none of them passed all six gates. That is what the harness is for.

---

### Background

| | |
|---|---|
| **Systems** | Oracle OPERA PMS, daily, across two 5-star properties |
| **Scale** | Peaks of 50–60 check-ins and check-outs in a day |
| **People** | Head Concierge: led the team, trained four people into the role |
| **Training** | Vocational qualification in computer systems, networking and hardware |
| **Languages** | Spanish (native), English (C1), Italian (conversational) |
| **Status** | Spanish and EU citizen, available immediately |

---

### How I work

All six repositories run their full test suite on Linux and Windows on every commit, and each one documents what its own review found wrong — a duplicate column that was silently dropping data, five errors in verification code that was supposed to be the thing doing the checking, a `0.00` in a rate export read as the cheapest room in the hotel, a request header of my own that sent hotel websites into a redirect loop so the tool called a working site unreadable, a capital-letter rule that let the emptiest headline in my own test set sail through as four names, and a missing request parameter that made a property's every room look uncategorised while nothing failed.

That last one is the one I would want to be asked about. The fix was not adding the parameter. The fix was a check that stands the others down and says *I could not join these two things, so I am not going to accuse you of anything* — because the difference between "your hotel is broken" and "my request was wrong" is the difference between a client who trusts you and one who does not.

I would rather publish the mistakes than a clean story, because the clean story is the one nobody can check.

[LinkedIn](https://www.linkedin.com/in/pedrovargascaro)
