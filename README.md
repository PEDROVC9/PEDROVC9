## Pedro José Vargas Caro

Five seasons in 5-star hotels, four of them with Oracle OPERA open in front of me every day. Now I build the software that side of the desk needs.

I am looking for a **fully remote role in implementation, onboarding or technical support**, at a company building software for hotels.

---

### What I build

**[pms-migration-check](https://github.com/PEDROVC9/pms-migration-check)** — checks a hotel's reservation export *before* it is imported into a new property management system.

The checks are not theoretical. They are the failures that reach the front desk a fortnight after a migration: a room sold twice on the same night, an arrival that moved by a month because nothing in the file said whether `03/04` meant March or April, a returning guest split into two profiles so their history is gone. I know what those cost because I was the one standing at the desk when they surfaced.

21 checks · 218 tests · Linux and Windows on every commit · no runtime dependencies

**[rate-parity-check](https://github.com/PEDROVC9/rate-parity-check)** — compares what the OTAs charge for a hotel's rooms against what the hotel charges, and only calls it a breach when the two offers are the same product.

Most parity reports stop being read, because most of what they flag is not a breach: a prepaid room-only rate held up against a flexible bed-and-breakfast rate is two products at two prices. This one compares only when the stay date, room, occupancy, board basis, cancellation terms, minimum stay, currency and tax basis all agree, and names the attribute that stopped it when they do not. It also reports what no parity report mentions — the channel that displays a higher price and leaves you less, once commission is off.

21 kinds of finding · 332 tests · Linux and Windows on every commit · no runtime dependencies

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

All three repositories run their full test suite on Linux and Windows on every commit, and each one documents what its own review found wrong — a duplicate column that was silently dropping data, five errors in verification code that was supposed to be the thing doing the checking, a `0.00` in a rate export read as the cheapest room in the hotel. I would rather publish the mistakes than a clean story, because the clean story is the one nobody can check.

[LinkedIn](https://www.linkedin.com/in/pedrovargascaro)
