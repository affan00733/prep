# 🏢 KOS AI — Company Research & Background (plain-language version)
### What's true, who the people are, and the risks. (Not study material — but read it; some of it is useful context for the trial.)

> **About this version:** hard or medical words are explained in simple words with the technical word in brackets — like *blood sugar (glucose)*.
>
> **Quick word list for this doc:**
> - **No-needle blood-sugar watch (non-invasive CGM)** — KOS's product "Argus": a wrist device that tries to read blood sugar using light, not a needle.
> - **Accuracy score (MARD)** — how far off a sugar sensor is from a lab test, on average (lower is better; under ~10% is good).
> - **FDA approval (clearance)** — US government sign-off needed before a medical device can be sold.
> - **Build from zero (train from scratch)** — make an AI model learn from your own data, starting from nothing (vs. adjusting a ready-made one, "fine-tuning").
> - **Money transfer app (Zelle)** — a bank-to-bank payment app; transfers can't be reversed.
> - **Confidentiality agreement (NDA)** — a contract promising not to share what you see.

> **Bottom line up front:** KOS Inc is a **real, registered company** and the **interview is real** (verified-domain email, genuine calendar invite, professional docs). But it is **early, apparently unfunded, and over-marketing** — most headline claims (Stanford Medicine partnership, a registered clinical trial, Series A funding, 97%/sub-9% MARD validation, ICAIRME "best paper," "5 patents/45 pending") are **self-reported and unverified, and several appear false or misleading.** **Attend, but protect yourself financially and verify the big claims in person.**

---

## 0. ⭐ Confirmed directly by the recruiter (Kai Werner call) — use as authoritative
*These came straight from Kai in the scheduling call, so treat them as the most reliable facts you have about how the company actually works:*
- **Four teams:** (1) **time-series** — the heart-failure monitoring and glucose monitoring models; (2) **NLP** — the ecosystem that translates real-time physiological data into actionable input for insulin management, diet, and activities; (3) **research** — new applications and methods; (4) **backend/infra/applied-ML.**
- **Flagship multimodal product:** photograph a plate of food → combine **food image + time-series physiology (glucose/PPG) + patient history** → **predict post-meal glucose**, all in one model. Kai admits **"there's less image right now in our pipeline"** — i.e., the image side is an open problem you may be asked to design or prototype.
- **⭐ They TRAIN MODELS FROM SCRATCH — they do NOT fine-tune.** Kai, verbatim: *"We don't fine-tune models. We have our own models, we get all the data, and then we build our own LLMs."* **This is the single most important strategic fact** — it shifts your prep toward training-from-scratch, SSL pretraining, data pipelines, and architecture design, with LoRA/PEFT kept only as a contrast.
- **Compute:** one **Blackwell RTX 6000** now; more NVIDIA Blackwell racks + a next-gen (Vera-Rubin-class, "not even out yet") system on the way; "servers running all night long." *(Reference it naturally — Kai told you this; don't claim independent knowledge of it.)*
- **Clinical:** **four CGM data-collection studies — two in the US, two in Europe**; a **heart-failure study at Stanford Medicine**; Stanford Research Park ties (recruits from the Schools of Engineering, Medicine, and GSB).
- **Hiring ~20 ML engineers by end of summer**, about halfway there — so they're scaling fast and the bar is "be excellent at one thing," not a polished FAANG loop.
- **Grading philosophy (from Kai):** *"We don't want it to be good everywhere, we want you to be really good at one specific thing"* — you may skip a category you don't know (e.g., the hardest signal processing), but you must fill your main domain (AI/ML architecture) exhaustively.

> ⚠️ **Note the tension with §3 below:** Kai *says* they train their own LLMs from scratch on a single RTX 6000 (plus incoming racks). Training foundation-scale LLMs from scratch on that hardware is ambitious — likely they pretrain modestly-sized domain models, not GPT-scale LLMs. Take the *intent* (they value from-scratch training and own their data) as real and prep-relevant; treat the "build our own LLMs" scale as aspirational. Don't challenge it in the room — engage it ("I'd pretrain a domain model with SSL on your unlabeled PPG, then…").

---

## 1. What's confirmed (reassuring)
- **Real entity:** KOS Inc, incorporated in California **April 24, 2020** (doc #4586394). HQ at Stanford Research Park (3000 El Camino Real, Suite 3-120; the trial invite/docs use **950 Page Mill Road, Palo Alto** — likely an office move, now consistent across the invite and attachments).
- **Serious board** (heavyweight for the size): Bruno Strigini (ex-CEO Novartis Oncology), Jeffrey Berkowitz (ex-EVP UnitedHealth/Optum), Dr. Edward Griffor.
- **Real recruiting infra:** verified email **kw@kos-ai.com** (TLS, mailed-by kos-ai.com), genuine Google Calendar invite to your umd.edu address (Mon Jun 22, 12:00–8:00 PM), professional trial-day + expense docs, a Gusto careers board (the "AI Researcher – Multimodal Physiological Modeling" and "Engineering Trial Day" postings are real).
- **Headcount:** ~28–29 (Tracxn/PitchBook).
- **Flying you in + reimbursing travel is standard** at real companies — not a scam signal by itself.

## 2. What's the product
- **Argus** — wrist-worn, non-invasive continuous glucose monitor using **multi-wavelength PPG + deep learning**, with calibration refreshes every 2–3 months, claimed $349 price. **In clinical trials, not for sale.**
- A second **cardiovascular / heart-failure** product exists only as a marketing tagline — no public technical detail.
- Also referenced: "Blueberry" (older IoT health wristband) and "Hera AI" (negligible public footprint).
- From your meeting: they're exploring an **image-based food-photo → post-meal-glucose** feature, have an NLP team translating physiological data into insights, and train on Blackwell/RTX 6000 GPUs.

## 3. What's unverified or misleading (the honest part)
- **"In Collaboration with Stanford Medicine"** — no Stanford source acknowledges any KOS partnership. The only real "Stanford" link is leasing space in Stanford Research Park (a commercial park with 150+ tenants — confers no academic affiliation).
- **"100+ participant study, Sept 2025, Stanford + Sutter Health"** — **no clinicaltrials.gov / WHO ICTRP registration found**; Sutter makes no mention of KOS. Uncorroborated.
- **"Series A Funding" (a big early investment round)** — there's **no public record of any investment** (companies normally file paperwork for this; KOS hasn't, and one tracking site lists them as having raised nothing). The "$50M raised" results online belong to *different, unrelated* companies with similar names. So treat "we're funded" as unproven.
- **"97% accuracy, sub-9% MARD, clinical-grade"** — self-reported internal testing; no peer-reviewed validation. (KOS reports easier *classification* accuracy, not MARD.)
- **"2025 ICAIRME Best Paper on AI Edge Devices"** — ICAIRME is a low-selectivity, pay-to-present conference; the paper couldn't be located in any index. Minimal scientific weight.
- **CEO "5 patents, 45 pending"** — public databases show only ~4 records (one granted **design** patent D1033427 + three 2022 applications). No granted utility patents; no support for "45 pending."
- **FDA:** no clearance; the FDA has stated **no** non-invasive glucose smartwatch/ring has ever been authorized (Feb 21, 2024 safety communication). KOS's own target slipped from "Q4 2025" (March 2025 PR) to "Q2 2027" (current site).
- **Source quality:** nearly all favorable claims trace to a **single March 2025 paid press-release push** (GlobeNewswire/Getnews) syndicated to Grit Daily, Smartech Daily, Yahoo Finance reprints, etc. — not independent journalism.

## 4. People you may meet
- **Schalal (Shalal) Habib** — Founder/CEO. Holds wearable-hardware patents; public background otherwise thin.
- **Abhinav Agarwal** — "Head of Machine Learning"; credited with Argus models + a structured-pruning framework; early-career profile (AI-education instructor roles). His pruning specialty = exactly your strength; you can speak to it from *real* venues.
- **Kai Werner** — your recruiter (listed variously as "Head of Clinical Research and People" / VP); prior JUMP Investors internship.

## 5. The financial risk (the one thing that can actually cost you)
- Reimbursement is **Zelle, after the fact, capped at $750**, with a signed form. Zelle is **irreversible** — you front 100% and rely on goodwill. (Docs disagree on timeline: 14 vs 30 days.)
- The expense form footer lists **kai@kosai.com** (no hyphen) while emails come from **kw@kos-ai.com** — send the completed form to the **verified kw@kos-ai.com** address.

### Protect yourself:
- ✅ Book **refundable** flights/hotel; keep total **≤ $750** (assume you might eat the cost).
- ✅ Keep every receipt; submit the form promptly to **kw@kos-ai.com**.
- ✅ **Never pay KOS anything** — no deposit, equipment, "certification." Reimbursement only flows *to* you.
- ✅ Read the confidentiality agreement (NDA) on arrival; **don't sign anything that hands KOS ownership of all your ideas/work (broad "IP assignment")**; this version of the trial is unpaid (an earlier posting mentioned $500/$100 — worth asking).
- ✅ Don't book a tight return flight on the 22nd — the doc warns the day can run past 5:30 PM.

## 6. Smart verification questions to ask (double as senior signals)
- "Can you share the ClinicalTrials.gov NCT number and the Stanford/Sutter investigators leading the study?"
- "What's your current funding stage and runway? Who are your investors?"
- "Is there a peer-reviewed publication or independent validation of the accuracy figures?"
- "What's the FDA pathway/status, and why did the target move from Q4 2025 to Q2 2027?"
- "What's the MARD against a reference CGM?" (They quote classification accuracy — this is the real metric.)

## 7. Decision thresholds
- **Walk away / serious concern** if: they can't name a real registered study or real Stanford/Sutter doctors running it; the travel repayment turns vague or flips into *you* sending *them* money; they pressure you to sign away ownership of all your work; or promised trial-day pay isn't put in writing.
- **Upgrade to "promising early bet"** if: a real closed round/term sheet, a registered trial, named institutional collaborators who confirm, granted utility patents, and a straight answer on the FDA delay.

**Net:** legit enough to attend; not legit enough to quit another option, skip negotiating guaranteed cash, or value their equity highly — until the funding/trial/regulatory questions are answered. Going costs ≤$750 and a day; that's a reasonable bet on a real opportunity.
