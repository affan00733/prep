# 🎯 TRIAL-DAY PLAYBOOK — KOS AI (plain-language version)
### What will happen on the day, and exactly how to get the job
### Role: AI Researcher, Multimodal Physiological Modeling · 950 Page Mill Road, Palo Alto · about 8 hours

> **About this version:** every hard or medical word is explained in simple words, with the "official" word in brackets right after. Example: *blood sugar (glucose)*. If you see a bracket, the word inside is just the technical name for the simple thing before it.

---

## 📖 PLAIN-LANGUAGE GLOSSARY (read this once first)
*These words come up again and again. Learn these and the rest of the doc is easy.*

- **Blood sugar (glucose)** — the sugar in your blood that gives your body energy. Too high or too low is dangerous for people with diabetes.
- **Low blood sugar (hypoglycemia, "hypo")** — when blood sugar drops too low. Dangerous — can cause fainting. The watch must warn the user fast.
- **High blood sugar (hyperglycemia, "hyper")** — when blood sugar is too high.
- **After-meal blood sugar (postprandial glucose)** — how your blood sugar rises in the ~2 hours after you eat.
- **Light-on-skin heartbeat sensor (PPG — photoplethysmography)** — a sensor that shines light into the skin and measures the light that bounces back. Because blood pulses with each heartbeat, this signal can reveal heart rate, oxygen, and (KOS hopes) blood sugar — all **without a needle (non-invasive)**.
- **No-needle blood-sugar watch (non-invasive CGM — Continuous Glucose Monitor)** — KOS's product "Argus": a wrist device that tries to read blood sugar continuously using light, not a needle.
- **Oxygen level in blood (SpO2)** — the percent of your blood that is carrying oxygen. A pulse oximeter (the finger clip at hospitals) measures this with light.
- **Heart-rate variability (HRV)** — the tiny changes in time between heartbeats; a health signal.
- **Signal (time-series)** — data that comes in over time, like a heartbeat trace or blood-sugar readings every few minutes.
- **Many-input model (multimodal model)** — one AI model that takes in different *kinds* of input at once — here: a **photo** of food, a **signal** (blood sugar/heartbeat over time), and **text** (the patient's history) — and combines them.
- **Build a model from zero (train from scratch)** — make an AI model learn entirely from your own data, starting from nothing. KOS does this. The opposite is **adjusting a ready-made model a little (fine-tuning)**.
- **Teach a model on unlabeled data first (self-supervised pretraining, SSL)** — let the model learn the general shape/patterns of lots of data that has *no answer labels* yet, before teaching it the real task with the small amount of labeled data you have. Useful when labels are expensive.
- **Cheap way to adjust a big model (LoRA / PEFT)** — instead of retraining a whole model, you bolt on a tiny add-on and train only that. Fast and cheap. Good for *adjusting*, not for *building from zero*.
- **Accuracy score for sugar sensors (MARD — Mean Absolute Relative Difference)** — on average, how far off the sensor's readings are from a lab blood test, as a percentage. **Lower is better; under 10% is considered good.**
- **Safety chart for sugar sensors (Clarke / Parkes Error Grid)** — a chart that doesn't just ask "how close was the reading?" but "would the error have led to a dangerous decision?" Readings in **zones A and B are safe**; C, D, E are dangerous.
- **Don't mix the same person across practice and test (subject-wise split)** — when testing the model, never let data from the same person appear in both the "learn" set and the "test" set. If you do, the model cheats by recognizing the person instead of truly reading their sugar, and the score looks better than it really is.
- **Running the model in the real product (production / deployment)** — taking a model out of the lab and making it actually work, fast and reliably, inside the watch and phone app for real users.
- **On the device vs. in the cloud (on-device vs. cloud inference)** — "on-device" = the model runs on the watch/phone itself (fast, private, works offline). "Cloud" = the model runs on big servers over the internet (more powerful, but needs connection).
- **Shrinking a model to run on small hardware (quantization)** — making a model smaller and faster (e.g., using simpler numbers) so it fits on a watch without draining the battery.
- **The model getting worse over time (drift)** — real-world data slowly changes, so a model that was accurate can quietly become wrong. You must watch for this and retrain.
- **Updating the model over the air (OTA — Over-The-Air update)** — pushing a new model version to the watch remotely, like a phone software update.
- **Health-data privacy law (HIPAA)** — US law requiring patient health data be kept private and secure.
- **Medical-software rules (FDA SaMD — Software as a Medical Device)** — the US government (FDA) regulates software that makes medical decisions. A blood-sugar model counts.
- **Pre-approved update plan (PCCP — Predetermined Change Control Plan)** — a plan you file with the FDA *in advance* listing the kinds of model updates you're allowed to ship later without re-asking permission each time.
- **Good AI-in-medicine practices (GMLP — Good Machine Learning Practice)** — an FDA list of best practices for building medical AI responsibly.

---

## 📑 Contents
- [§0 — The one most important thing](#s0)
- [§1 — What's confirmed about the day](#s1)
- [§2 — Quick truth-check on the company](#s2)
- [§3 — TEST 1: the ~6–7 hour technical test, section by section](#s3)
- [§4 — TEST 2: the 1-hour "make it real" test](#s4)
- [§5 — Hour-by-hour plan for the day](#s5)
- [§6 — Six ways the day could go, and how to handle each](#s6)
- [§7 — How to be in the top 1% and get hired](#s7)
- [§8 — The final presentation + questions to ask them](#s8)
- [Appendix — research to mention, honesty notes](#appendix)

---

<a name="s0"></a>
## §0 — The one most important thing

The recruiter (Kai) said it plainly: **"We don't want you good at everything — we want you really good at one thing."** If a section covers something you don't know (like the hardest signal math), you're allowed to **skip it**. But you **must** fill your strongest section — **AI/ML model design** — completely and brilliantly.

What this means for your whole day:
- **Don't** try to answer a little bit of everything.
- **Do** go very deep on designing many-input AI models (multimodal models) for health signals — that's your strength and exactly what they need.
- **Test 2 is built from your Test-1 answers.** So whatever you propose in Test 1, make sure you can defend how to actually run it in the real product. Propose complete, sensible designs — not clever half-ideas.

**Your job all day:** be visibly the best "AI model designer for health data" they've ever tested, and make every idea something you could actually ship.

---

<a name="s1"></a>
## §1 — What's confirmed about the day

**From KOS's official "Trial Day" instructions:**
- **About 8 hours total.** Planned to end around 5:30 PM but **may run longer** — so don't book an early flight home. (Office to the airport is 25 minutes, up to 1 hour in traffic.)
- Order of the day: a short **welcome + office tour** → **Test 1 — the technical test (about 7 hours)**, where you work on real tasks for the role → **Test 2 — the specialization test (1 hour)** → a **short presentation and wrap-up** with some KOS team members.
- Test 1 can include any mix of: **coding tasks, code review (finding bugs in someone else's code), brain-teasers (logic puzzles), system design (planning how a big software system fits together), and signal processing (working with the light-on-skin heartbeat signal — PPG).** Their doc says to **study PPG** (heart rate, oxygen, and continuous blood-sugar monitoring) because it's central to their product.
- You'll **sign a confidentiality agreement (NDA)** on arrival. **No personal items at your desk** — no phone, laptop, smartwatch, tablet; everything goes in a **locker**. You work on **KOS's computer.** You may **not** record or keep any of the test material.
- **Lunch is provided** (tell them about food allergies). **Dress is business-casual.**
- **They pay you back for travel** within **30 days**, once you send the form plus all your receipts. Address: **950 Page Mill Road, Palo Alto, CA 94304.** When you arrive, **call or text Kai at (650) 666-9721.**

**From the call with Kai (extra detail):**
- Kai described it as a **6-hour technical test + 1-hour specialization test** (their written doc says 7 + 1). Either way, plan for **about 6–7 hours** of technical work with several questions per section.
- The 1-hour test is **five follow-up questions** about **how you'd actually run your Test-1 ideas in the real product.**
- **Their grading rule:** be excellent at one thing; skip what you don't know; fill your main area fully.
- After both tests, they decide whether to offer you the job.

---

<a name="s2"></a>
## §2 — Quick truth-check on the company

**Confirmed by Kai (you can rely on this):**
- **Four teams:** (1) **signal team** — builds the heart and blood-sugar models from the over-time data; (2) **language team (NLP)** — turns the health readings into useful advice for the user (insulin, diet, activity); (3) **research team** — explores new ideas; (4) **engineering/infrastructure team.**
- **Their flagship new product:** take a **photo of your plate of food**, combine it with your **blood-sugar/heartbeat signal** and your **medical history**, and **predict how your blood sugar will rise after the meal.** All in one many-input model. Kai admits the **photo part is still early** — so they may ask you to design it.
- **⭐ They build models from zero (train from scratch); they do NOT just adjust ready-made ones (fine-tune).** Kai's exact words: *"We don't fine-tune models. We have our own models, we get all the data, and then we build our own."* **This is the most important fact for your prep** — focus on building-from-zero, teaching on unlabeled data first (SSL), and data pipelines. Keep the cheap-adjustment method (LoRA) only as a comparison.
- **Their computers:** one top NVIDIA chip now (a "Blackwell RTX 6000"), with more on the way; "servers running all night." Just mention it naturally — Kai told you, so don't pretend you found it yourself.
- **Medical studies:** four blood-sugar data-collection studies (two in the US, two in Europe); a heart study at Stanford Medicine.
- They're **hiring ~20 ML engineers** by end of summer, about halfway done.

**Marketing claims to NOT repeat as fact:** their public accuracy numbers (around 91% and 93%), an "FDA approval by late 2025," funding amounts, and a formal Stanford partnership are all from one company press release and are **unconfirmed.** Quietly knowing that a no-needle blood-sugar reading is genuinely hard, and not parroting the marketing numbers, makes you look **senior and trustworthy.** Repeating the numbers makes you look junior.

---

<a name="s3"></a>
## §3 — TEST 1: the ~6–7 hour technical test, section by section

> **Rule for every task: show your thinking.** Start each task by writing a few lines: what you're assuming, the options you considered and which you picked and why, and how you'd check it works. Their grading rewards visible thinking — and Test 2 is built from what you write here. So write things you can defend.

### 3A — AI/ML MODEL DESIGN (your main area — fill this completely)
This is where you win the day. Expect several open-ended "design a model for…" questions. Go deep.

**Q1 — Design, from zero, a model that reads blood sugar (glucose) from the light-on-skin signal (PPG).**
- **Set it up as:** predict the actual number (e.g., in mg/dL) **and** also predict the category (low / normal / high), so the model cares about the clinically important thing.
- **Inputs:** short windows of the light signal from several light colors (wavelengths), plus simple shape features of each heartbeat (peaks, dips, width).
- **Model shape (built from zero):** a stack that first finds patterns in the wave shape, then looks at how beats change over time, then outputs the number and the category.
- **Loss (what the model tries to minimize):** make **low-blood-sugar mistakes hurt the most**, because missing a "hypo" is the most dangerous error.
- **⭐ Most important point to say out loud:** use a **don't-mix-the-same-person split (subject-wise split)** when testing — otherwise the model cheats by recognizing the person and the score is fake.
- **Grade it with:** the accuracy score (MARD) and the **safety chart (Clarke/Parkes error grid)** — % of readings in the safe zones. Mention the good bar is **MARD under 10%.**
- Because true blood-sugar labels are scarce and expensive, **first teach the model on lots of unlabeled signal (SSL pretraining), then** train it on the small labeled set. This matches how KOS works.

**Q2 — ⭐ THE BIG ONE: design the "photo of food + blood-sugar/heartbeat signal + patient history → after-meal blood sugar" model.**
This is their flagship. Structure your answer like this:
- **What it predicts:** the whole 2-hour blood-sugar curve after the meal, plus simple summaries (the peak, when it peaks, the total rise). The curve drives advice; the summaries are easy to explain.
- **One small "reader" for each kind of input (built from zero, optionally pretrained):**
  - *Photo:* a vision model that, as a helpful side-task, also estimates the food's **carbs/protein/fat/grams** — this both helps accuracy and makes the model explainable. **Design it to still work if the photo is missing** (their current gap).
  - *Signal (blood sugar + heartbeat + movement):* feed in the **blood-sugar trend just before the meal** as a strong hint.
  - *History (text/numbers):* the person's diabetes type, medicines, and body measures.
- **How to combine them (fusion):** let the readers **"talk to each other" (cross-attention)** rather than just gluing their outputs together — this is the approach the research community trusts most. **⭐ During training, randomly hide the photo sometimes (modality dropout)** so the model learns to cope when there's no photo — this directly fixes their weak spot and is a top-1% detail.
- **New-user problem (cold-start):** start everyone on a general model, then **personalize to each user** as their own blood-sugar history builds up.
- **⭐ The clever data trick:** the blood-sugar sensor **labels its own data automatically** — it records the true sugar continuously, and you line it up with each meal using the photo's timestamp. So you don't need humans labeling every meal.
- **Grade it with:** the don't-mix-the-same-person split, the accuracy score (MARD) and curve error, and — most clinically useful — **does it correctly rank that one person's meals from least to most sugar-spiking?**

**Q3 — Heart-failure model from the over-time signal (their other product).**
Depends on the goal: predict risk of a flare-up, or forecast the trend. Use heartbeat-variation and wave-shape features. Because flare-ups are **rare**, make the rare cases count more and **report the right score for rare events (PR-AUC), not plain accuracy.**

**Q4 — "We build from zero. How would you train a model on health signals when labels are scarce?"**
First teach it on the big pile of **unlabeled** signal (SSL pretraining), then train on the small labeled set. **⭐ Then contrast the two approaches out loud:** "Because you own the data, building the core model from zero makes sense; the cheap-adjustment method (LoRA) is the right tool for small tweaks per device or per group, not for the core model." Knowing **both, and when each fits**, is the senior move — and it agrees with Kai instead of arguing.

### 3B — SIGNAL PROCESSING (the light-on-skin signal)
Be ready, but you may skip the hardest math if stuck. Core toolkit, in plain terms:
- **Clean the signal:** keep only the frequency range where heartbeats live, and filter in a way that doesn't shift the wave's timing.
- **Remove movement noise:** the watch's motion sensor (accelerometer) tells you when the arm moved, so you can subtract that noise; and **throw out windows that are too messy (low signal quality).**
- **Oxygen (SpO2):** compare how two light colors (red and infrared) are absorbed — that ratio maps to oxygen level.
- **Heart rate:** find the repeating peaks, or look at the signal's main frequency.
- **Smart framing (covers your weak spot):** say you'd use a **mix** — let the AI learn the patterns while you feed in a few known cleaning steps. Shows good judgment even if you skip the deep math.

### 3C — CODING TASKS (have these ready in PyTorch)
- A data loader for over-time signals that **builds in the don't-mix-the-same-person split.**
- A function that chops the signal into overlapping windows, plus a splitter that groups by person.
- A small model block, a clean training loop (with the usual safety bits), and a scoring file (MARD, safe-zone %).
- **⭐ Write the safety-chart (Clarke/Parkes) zone check from scratch** — a classic "do they really know glucose ML" task.
- Clean, well-commented code with at least one small test. **Neat and clear beats clever.**

### 3D — CODE REVIEW (bugs to spot fast)
- **Cheating data leaks:** scaling the data using info from the test set; splitting randomly when you should group by person; letting the model peek at future readings.
- **Train/test mistakes:** forgetting to switch the model to "evaluation mode" before testing.
- **Wrong score:** using plain accuracy on rare-event data; reporting a score on the wrong scale.
- **Math slips:** dividing by zero, etc.
- **Always say:** what the bug is → why it matters (especially if it's a safety issue) → how to fix it.

### 3E — BRAIN-TEASERS / PROBABILITY / ESTIMATION
- **Probability:** "If low blood sugar is rare, and the alarm is X% sensitive, how often is an alarm actually correct?" (This is exactly the kind of thing they'd ask.)
- **Estimation ("Fermi"):** "How much labeled data would you need to hit good accuracy?" or "How much data do their four studies produce per day?" Just state your assumptions and show the simple math.

### 3F — CONCEPTUAL ML (know these cold, in plain terms)
- **Overfitting** (model memorizes instead of learning) and how to prevent it.
- **Which "loss" to use** (make dangerous errors hurt most).
- **Which score to report** (MARD and the safety chart, not plain accuracy).
- **The person-split rule** (don't mix the same person — explained above) and **why mixing inflates the score.**
- **Rare-event handling** (low blood sugar is rare; weight it more).
- **Fairness across skin tones:** the light signal behaves differently on different skin tones — say you'd check the model works fairly for everyone.

### 3G — SYSTEM DESIGN (planning the whole software system)
Likely prompt: *"Design the system that collects data from four medical studies, retrains the model from zero every night, and ships it to the watch and phone."* Cover, in plain terms: getting the data in securely, lining up meals with sensor readings, storing and versioning models, training on their big computers, **checking the model passes a safety bar before it goes live**, shipping updates to watches (OTA), watching for the model getting worse (drift), and keeping health data private (HIPAA). Draw the boxes-and-arrows. **⭐ Say it in AWS (KOS's stack): study files → S3; ingest → Kinesis → Managed Flink; clinical data → RDS PostgreSQL, telemetry → DynamoDB, time-series → Timestream; retrain nightly → SageMaker Training; safety-gate on a subject-wise hold-out → Model Registry; ship → SageMaker Neo + IoT Greengrass OTA; monitor → Model Monitor + CloudWatch. Lock in "RDS for clinical, DynamoDB for telemetry."** *(Full AWS detail in System Design doc §13.)*

---

*(Part 2 below: Test 2, the hour-by-hour plan, the six scenarios, the get-hired strategy, the presentation, and the appendix.)*

<a name="s4"></a>
## §4 — TEST 2: the 1-hour "make it real" test

Five follow-up questions about taking **your big Test-1 model (the food-photo + signal + history → after-meal blood sugar model)** and **actually running it in the real product.** This is about remembering, not inventing — so prepare these in advance.

**Q1 — Should the model run on the watch/phone, or on big servers (on-device vs. cloud)?**
Use a split approach. A **small model on the watch** does the urgent, private jobs — checking signal quality, heart rate, oxygen, and the **low-blood-sugar alarm** (this must work even with no internet). The **big food-photo model** runs on the **phone or cloud**, since the photo is taken on the phone. Make the on-watch model small and fast by **shrinking it (quantization)**, aiming for under ~100 milliseconds and low battery use. **In AWS:** watch model compiled with **SageMaker Neo**, shipped via **IoT Greengrass**; phone/cloud model on a **SageMaker endpoint** or **vLLM-on-EKS**. **⭐ Mention your own work shrinking a model from 150 ms to 90 ms, and running an image model on a phone under 150 ms — proof you can hit these limits.**

**Q2 — How do you shrink the model without losing safety?**
Shrink it (quantization); if accuracy near the danger thresholds drops, retrain it *while* shrinking (quantization-aware training). Also **teach a small model to copy a big one (knowledge distillation).** **⭐ Check the shrunk model on the safety chart, not just the average error** — a tiny error rise that pushes readings from the safe zone into a risky zone is unacceptable. **In AWS:** **SageMaker Neo** compiles/quantizes for the watch MCU; validate the shrunk model in the **Model Registry** gate before it can ship.

**Q3 — How do you watch for the model getting worse across millions of watches (drift)?**
Watch whether the incoming data is changing (signal quality, photo types), whether the predictions are changing, and — where you have true sugar values — the live accuracy. Build dashboards split by group (skin tone, device version, country). Retrain when things drift. You can do this because the **sugar sensor labels its own data.** Watch for feedback loops (the model changes how users eat, which changes the data). **In AWS:** **SageMaker Model Monitor** schedules drift checks; **CloudWatch** dashboards/alarms split by group; drift auto-triggers a retrain via **Step Functions / EventBridge**.

**Q4 — Updates, versions, and medical rules?**
Keep a record of every model version (which data, code, and weights made it). **Before any model goes live, it must pass an automatic safety check** (safe-zone %, fairness, speed). Roll out updates to a **small group first, with instant rollback (canary release)**. **Medical rules:** a blood-sugar product is regulated software (FDA SaMD); file a **pre-approved update plan (PCCP)** so you can ship allowed updates without re-asking each time, follow the **good-practice list (GMLP)**, and keep **privacy (HIPAA)** records. **In AWS:** versions in **SageMaker Model Registry**; canary OTA via **IoT Greengrass** cohorts with instant rollback; audit trail in **CloudTrail (21 CFR Part 11)**; **BAA + KMS + HealthLake (FHIR)** for PHI. Note honestly that KOS isn't approved yet, so building this discipline now is an advantage — a good thing to say out loud.

**Q5 — How do you scale the building-from-zero training and the serving to millions?**
*Training:* spread the work across their big NVIDIA computers, retrain nightly ("servers all night"), and keep everything reproducible. *Serving:* auto-scaling servers for the big model, a fast small model on the watch, and cheap updates. **In AWS:** **SageMaker Training** (spot + distributed) nightly; serve on **SageMaker endpoints** (real-time for clinical, Serverless for bursty) or **vLLM-on-EKS**; scale-to-zero compute is the cost lever. **⭐ Mention your 99.98% cost cut at MSCI as proof you make large-scale AI cheap to run.**

---

<a name="s5"></a>
## §5 — Hour-by-hour plan for the day (~8 hours)

- **Before the day:** sleep well; **eat before you arrive** (no phone or notes allowed inside). Business-casual. Expect to sign the confidentiality form (NDA) and lock away your phone.
- **0:00–0:30 — Welcome + tour + instructions.** Listen for which of the four areas they stress. Ask: what software is on the computer, is the internet/docs available, and how much time per section.
- **0:30–1:00 — Plan.** Read **all** of Test 1 first. Match each section to your strengths. Give most of your time to **AI/ML model design** (your main area); set aside blocks for coding and system design; decide now which weak section (probably the hardest signal math) you'll skip — **but never skip model design, and fill it completely.**
- **1:00–4:00 — Deep work block 1:** the **big food-photo model** and the **build-from-zero training plan.** Write design notes with simple diagrams, your assumptions, the options you weighed, and how you'd test it. **This is where you win.**
- **4:00–4:45 — Lunch (provided).** Keep thinking; mentally rehearse your Test-2 answers.
- **4:45–6:30 — Deep work block 2:** coding task(s) with a small test, code review, system design. Touch the signal section enough to show you're competent; skip only the hardest math if it eats your main-area time.
- **6:30–7:00 — Tidy up:** clean your code and write a short summary note for each task explaining your choices (graders reward visible thinking). Make sure every idea is one you can defend in Test 2.
- **7:00–8:00 — Test 2:** the five "make it real" questions — answer fully, in order, naming real tools and safety checks.
- **Wrap-up:** present to a few KOS team members (see §8).

**Staying sharp with no phone:** keep a running notes file on their computer to hold your thoughts; take 2-minute breaks between blocks; drink water; **do your hardest thinking before the after-lunch slump.**

---

<a name="s6"></a>
## §6 — Six ways the day could go, and how to handle each

**(a) Mostly AI/ML model design — your home turf.** Best answer: the full many-input model with readers that talk to each other (cross-attention), random photo-hiding (modality dropout), unlabeled-first teaching (SSL), the person-split test, and the safety chart. Connect to: your many-input AI work, your award-winning LoRA project, your medical-image (MRI) work.

**(b) They focus on the food-photo product.** Show the photo reader (with the carbs/fat side-task), readers talking to each other, **working even with no photo** (their gap), and the self-labeling sensor trick. Connect to: your many-input AI + on-phone model work.

**(c) They focus on building-from-zero + data pipelines.** ⭐ **Most likely, given Kai's comments.** Show unlabeled-first teaching, a data-collection/labeling plan for the four studies, training on their big computers, and the contrast vs. the cheap-adjustment method. Connect to: your production-ML and cost-cutting work.

**(d) Heavy signal math — your weak spot.** If it's the *only* section and you're strong elsewhere, do the doable parts (cleaning, signal-quality, oxygen ratio, features) and lean on the "mix AI + known steps" framing; **don't burn your main-area time on the hardest math.** Be honest about your depth.

**(e) Heavy coding.** Clean PyTorch, person-split data handling, small tests, the safety-chart check from scratch. Connect to: your production-ML engineering.

**(f) Heavy system design.** The full "collect data → retrain nightly → safety-check → ship to watches" system with privacy and medical rules. Connect to: your large-scale, cost-cutting deployment work. *(Use the System Design doc.)*

---

<a name="s7"></a>
## §7 — How to be in the top 1% and get hired

**What sets the best apart from the merely good:**
- **Depth over breadth, on purpose.** Pick the many-input-model lane and be visibly the best they've tested — that's literally Kai's rule.
- **Real-world thinking inside your designs.** Every Test-1 idea should already anticipate the Test-2 questions (speed, drift, medical rules). That joined-up thinking is rare and wins.
- **Take the medicine seriously.** Use the accuracy score and safety chart, not plain accuracy. Bring up skin-tone fairness, the person-split rule, and dangerous-error weighting **without being asked.**
- **Honesty.** Don't oversell no-needle blood sugar; don't repeat KOS's unconfirmed numbers. Senior people respect this.
- **Show your thinking** in comments and short summary notes.

**Connect your real background to their needs (say these out loud):**
| Your work | Why it matters to KOS |
|---|---|
| Many-input AI systems (multimodal RAG/LVLM) | exactly the food-photo + signal + history problem |
| Award-winning small-model project (ChartDesign, LoRA, COLM 2026) | adaptation/efficiency — use it as the *contrast* to their build-from-zero approach |
| Shrinking models for phones (150→90 ms; image model under 150 ms) | proof you can fit a model on a watch within speed/battery limits |
| 99.98% cost cut at MSCI | proof you make big AI cheap to run for millions of users |
| Medical-image model (MRI tumor detection, Georgia Tech/Mayo) | medical AI + careful testing experience |
| Text classifier on 126k posts; live map app for 1,500+ users in 52+ countries | real, deployed software — relevant to their advice (NLP) team |
| **Published research paper (ASONAM 2023, 2nd Best Paper)** | **proof you do real research — your strongest verified credential; lead with it** |

---

<a name="s8"></a>
## §8 — The final presentation + questions to ask them

**How to structure your wrap-up presentation (~10–15 minutes):**
1. **State the problem** in plain medical terms.
2. **Your big model** — the simple diagram, why the readers talk to each other, and the new-user plan.
3. **How you'd build it from zero** on their data.
4. **How you'd run it for real** (on watch vs. cloud, drift, medical rules).
5. **Honest limits** + what you'd test next.
6. **One clear slide** connecting your background to their needs.
End with **calm confidence, not hype.**

**Smart questions to ask (these make you look senior and genuinely interested):**
- "Which of the four teams would I join first, and which team owns the food-photo blood-sugar model?"
- "What true blood-sugar reference are you testing against, and what accuracy (MARD) and safety-zone targets must a model hit before it goes live?"
- "Since you build from zero, how much labeled data do the four studies produce, and how do you make sure the model works on people it has never seen?"
- "What's the plan for medical approval — are you designing toward a pre-approved update plan (PCCP) so models can improve after approval?"
- "How do you balance running the big model on the watch vs. the cloud, given battery limits?"

---

<a name="appendix"></a>
## APPENDIX — research to mention, honesty notes

**Studies/systems worth name-dropping (shows you know the field):**
- **Zeevi/Segal, 2015** — followed 800 people and ~47,000 meals; a personalized model predicted after-meal blood sugar far better than simple carb-counting. The science behind the food→sugar product.
- **Nutrition5k** — predicting calories/nutrients from a food photo; the reference for the photo part.
- **GlucoLens (2025)** — predicting high blood sugar from wearable + diet data.
- **PaPaGei (2025)** — a "learn the patterns from lots of unlabeled light-signal data first" model; supports the build-from-zero, unlabeled-first approach.
- **Google PH-LLM (2025)** — turning wearable data into health advice with a language model; relevant to their advice (NLP) team.
- **The good bar:** a blood-sugar sensor with **MARD under 10%** is considered clinically good.

**🧮 The few formulas that might come up — explained simply:**
- **Heart rate** = `60 × (number of heartbeats found) ÷ (seconds recorded)`. Count the beats, turn it into beats-per-minute. (20 beats in 15 s → 80 bpm.)
- **Accuracy score (MARD)** = average of `(|sensor − lab| ÷ lab) × 100%` across many readings. The sensor's average % error vs. a real blood test. **Under 10% is good.** Example: (100 vs 90), (150 vs 160), (80 vs 100) → 11.1%, 6.25%, 20% → average **12.45%.**
- **Oxygen (SpO2)** = compare how **red** vs **infrared** light are absorbed (the "ratio of ratios"); that comparison maps to the oxygen %. Oxygen-rich and oxygen-poor blood absorb the two colors differently.
- **The rare-event alarm trap** = even a 93.5%-sensitive low-sugar alarm is only right about **1 in 3 times** if low sugar is rare (5% of the time), because most readings are fine and a few false alarms outnumber the real ones. Lesson: a "high accuracy" claim can mislead; weight things by how rare the event is.
- *(Full term-by-term breakdowns of every formula are in the Master Prep Guide, Appendix C.)*

**Honesty notes (carry these into the room):**
- KOS's accuracy/funding/approval/Stanford-partnership claims are **unconfirmed marketing** — never state them as fact.
- A **no-needle blood-sugar reading is genuinely hard and still debated** in science. The believable version is the **many-input approach** (photo + signal + history) with careful testing (MARD, safety chart, person-split).
- A few of your own project numbers are self-reported — **lead with the published ASONAM 2023 paper** and be ready to back up the rest with specifics. If they ask about the Mayo Clinic link, explain it clearly.
- **Don't show off about their Blackwell computers** — Kai already told you; just reference it naturally.

---

### One-line reminder (if your mind goes blank)
**Be the best many-input-model designer they've tested → lead with the food-photo + signal + history model (readers talk to each other, hide-the-photo training, learn-from-unlabeled-first, the sensor labels itself, person-split testing, safety-chart scoring, new-user plan) → make every idea runnable for real (watch vs. cloud, shrink it, watch for drift, medical rules, scale it) → be honest, show your thinking, use MARD and the safety chart, not plain accuracy.**
