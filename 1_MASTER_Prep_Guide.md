# 🎯 MASTER PREP GUIDE — KOS AI Trial Day (plain-language version)
### Role: AI Researcher, Multimodal Physiological Modeling · ~8-hour on-site, Palo Alto
### Goal: be in the **top 1%** and get the offer

> **About this version:** every hard or medical word is explained in simple words, with the technical word in brackets right after — like *blood sugar (glucose)*. The bracket is just the "official" name for the simple thing before it. Links (🎥 video, 📘 reading, 📄 paper) are kept so you can study each topic.
>
> **Tags used below:** **[LEARN]** = a topic you need to study · **[REVIEW]** = you already know it, just refresh. And a confidence level: 🟦 = know it cold, can build it from memory · 🟩 = can explain and use it · 🟨 = just know it exists.

---

## 📖 PLAIN-LANGUAGE GLOSSARY (read once first — the rest gets easy)

**Health & body words**
- **Blood sugar (glucose)** — the sugar in your blood that fuels your body. Too high or too low is dangerous for diabetics.
- **Low blood sugar (hypoglycemia, "hypo")** — sugar drops too low; dangerous; the watch must warn fast.
- **High blood sugar (hyperglycemia)** — sugar too high.
- **After-meal blood sugar (postprandial glucose)** — how sugar rises in the ~2 hours after eating.
- **Oxygen level in blood (SpO2)** — percent of blood carrying oxygen (the hospital finger-clip measures this).
- **Heartbeat-timing changes (HRV — heart-rate variability)** — tiny differences in time between beats; a health signal.
- **Heart trace (ECG)** — the classic heart electrical signal (the "spikes" graph).

**Sensor & signal words**
- **Light-on-skin sensor (PPG — photoplethysmography)** — shines light into the skin and measures what bounces back; because blood pulses with each beat, it reveals heart rate, oxygen, and (KOS hopes) blood sugar — all **without a needle (non-invasive)**.
- **No-needle blood-sugar watch (non-invasive CGM — Continuous Glucose Monitor)** — KOS's product "Argus."
- **Over-time data (time-series)** — data arriving moment by moment (a heartbeat trace, sugar readings every few minutes).
- **Frequencies (Fourier / FFT)** — any wiggly signal can be seen as a mix of simple waves of different speeds; finding those speeds reveals things like heart rate. The fast math tool for this is the **FFT (Fast Fourier Transform)**.
- **Sampling rate (Hz)** — how many readings per second. "64 Hz" = 64 readings each second.
- **Filter (bandpass / Butterworth)** — keep only the useful frequency range and drop the rest (noise).
- **Movement noise (motion artifact)** — junk in the signal caused by the arm moving.
- **Signal-quality check (SQI — Signal Quality Index)** — a score that tells you if a chunk of signal is clean enough to trust.

**AI / model words**
- **Model** — the AI program that learns from data and makes predictions.
- **Many-input model (multimodal model)** — one model that takes different *kinds* of input at once (here: food **photo** + **over-time signal** + **history text**) and combines them.
- **Build from zero (train from scratch)** — make a model learn entirely from your own data, starting from nothing. KOS does this.
- **Adjust a ready-made model (fine-tuning)** — take an existing model and nudge it for your task. KOS does NOT do this for their core models.
- **Learn-from-unlabeled-first (self-supervised pretraining, SSL)** — let the model learn general patterns from lots of data that has no answer labels, before training on the few labeled examples you have.
- **Cheap add-on training (LoRA / PEFT)** — bolt a tiny piece onto a big model and train only that piece. Fast and cheap; good for small tweaks, not for building from zero.
- **Shrink a model (quantization)** — make a model smaller/faster (simpler numbers) so it fits on a watch without draining battery.
- **Teach a small model to copy a big one (knowledge distillation)** — train a tiny "student" model to imitate a big "teacher."
- **Trim a model (pruning)** — remove parts of a model it doesn't really need, to make it smaller/faster.
- **Building blocks:** **CNN** = great at finding shapes/patterns in a signal or image; **transformer** = great at how things relate across a sequence; **LLM (Large Language Model)** = a transformer trained on lots of text (or other data) that can read/write; **VLM/LVLM** = a model that understands **images + text together**; **diffusion model** = an image model that builds a picture step by step from noise.

**Testing & medical-rules words**
- **Accuracy score for sugar sensors (MARD)** — on average, how far off the readings are from a lab test, as a %. **Lower is better; under 10% is good.**
- **Safety chart (Clarke / Parkes Error Grid)** — checks not just "how close" but "would the error cause a dangerous decision." **Zones A and B = safe.**
- **Don't-mix-the-same-person test (subject-wise split)** — never let one person's data be in both the learn set and the test set, or the model cheats by recognizing the person and the score looks fake.
- **Average error (RMSE / MAE)** — common ways to measure how far predictions are from the truth.
- **Run it for real (production / deployment)** — make the model actually work, fast and reliably, in the real watch + app.
- **On the watch vs. on servers (on-device vs. cloud)** — on-device = runs on the watch/phone (fast, private, offline); cloud = runs on big servers (powerful, needs internet).
- **Model getting worse over time (drift)** — real data changes, so an accurate model can quietly go wrong; you must watch and retrain.
- **Remote update (OTA — Over-The-Air)** — push a new model to the watch like a phone update.
- **Privacy law (HIPAA)** — US law to keep health data private.
- **Medical-software rules (FDA SaMD)** — the FDA regulates software that makes medical decisions.
- **Pre-approved update plan (PCCP)** — a plan filed with the FDA in advance listing updates you may ship later without re-asking.
- **Good medical-AI practices (GMLP)** — an FDA best-practices list for medical AI.

---

## 📑 Contents
0. [Strategy & the day](#s0) · 1. [Signal basics](#s1) **[LEARN]** · 2. [The light sensor: PPG/oxygen/sugar](#s2) **[LEARN]** · 3. [AI for over-time data](#s3) · 4. [LLMs & image-text models for KOS](#s4) · 5. [System design — every project](#s5) · 5.5 [⭐ AWS crash-course](#s5) · 6. [Shrinking models](#s6) · 7. [Stats & medical scores](#s7) · 8. [Coding practice (DSA)](#s8) · 9. [Day-by-day plan](#s9) · 10. [On the day](#s10) · A. [Best all-in-one resources](#sa) · B. [Your work → KOS map](#sb) · C. [🧮 Equations & calculations explained](#sc)

> **Three docs go together:** this is your **study material**. **`4_System_Design_Deep_Dive.md`** = full plans (with diagrams) for building each of your projects for real. **`5_Trial_Day_Playbook.md`** = what happens on the day + practice questions. Read all three.

---

<a name="s0"></a>
## SECTION 0 — Strategy & the day
**The day:** about 8 hours. Test 1 ≈ 6–7 hours (coding, code review, logic puzzles, **system design**, **signal work on the light sensor**, and **AI/ML model design = your main area**). Test 2 ≈ 1 hour = **five follow-up questions on how to actually run your Test-1 ideas in the real product.** Then a **short presentation** to KOS team members. No phone/laptop/smartwatch — you work from memory on their computer. Their instruction: **study the light-on-skin sensor (PPG)** — heart rate, oxygen, blood sugar.

**Winning strategy:** the recruiter's rule is **"be excellent at ONE thing; skip what you don't know."** Your one thing = **designing many-input AI models for health signals** (plus shrinking models for devices and running them for real). Fill that section completely; you may skip the hardest signal math. Be 🟦 on model design; 🟩 on the signal sensor; 🟦 on system design. **Quiet honesty about what's hard makes you look senior.**

**⭐ Biggest fact from the recruiter call:** KOS **builds models from zero; they do NOT adjust ready-made ones (fine-tune).** So lead your AI pitch with **building-from-zero + learn-from-unlabeled-first (SSL) + data pipelines**; keep the cheap add-on method (LoRA) only as a comparison. (See the reframe note in Section 4.)

---

<a name="s1"></a>
## SECTION 1 — Signal basics **[LEARN]** 🟩→🟦
*Your biggest gap; the highest-payoff section. Do it hands-on. "Signal" here = the wiggly heartbeat trace from the light sensor.*

### 1.1 Frequencies — the core idea
Any wiggly signal is a mix of simple waves of different speeds; pulling those speeds apart tells you things like heart rate.
- 🎥 3Blue1Brown — "But what is the Fourier Transform?" (~21 min, watch twice) — https://www.youtube.com/watch?v=spUNpyF58BY
- 🎥 3Blue1Brown — "Fourier series" (~25 min) — https://www.youtube.com/watch?v=r6sGWTCMz2k
- **🟩:** know that "finding the frequencies (Fourier)" turns a signal into the speeds it's made of, and a spike at one speed = a repeating beat (e.g., heart rate).

### 1.2 The fast way to find frequencies (FFT) — and why it's fast
- 🎥 Steve Brunton — "The FFT Algorithm" (~26 min) — https://www.youtube.com/watch?v=toj_IoCQE-4
- 🎥 Brunton — full "Fourier" playlist — https://www.youtube.com/@Eigensteve/playlists
- **🟦:** the slow way grows huge as data grows; the **FFT (Fast Fourier Transform)** is a clever shortcut that makes it fast. (If asked "why is the FFT faster," that's the answer: it reuses repeated work.)

### 1.3 How often to take readings (sampling) — and the trap
- 🎥 Brunton — "Nyquist Sampling Theorem" (~20 min) — https://www.youtube.com/watch?v=FcXZ28BX-xE
- 🌐 interactive demo — https://resources.nerdfirst.net/sampling.html
- **🟩:** you must take readings at **least twice as fast as the fastest wiggle you care about**, or fast wiggles get misread as slow ones (the "aliasing" trap). Heart-signal readings are usually 25–128 per second; heart-rate wiggles sit around 0.5–4 per second.

### 1.4 Cleaning the signal (filters) **[LEARN]** 🟦
- 📘 "IIR Butterworth in 12 lines" — https://www.dsprelated.com/showarticle/1119.php
- 📘 MathWorks filter overview — https://www.mathworks.com/help/signal/ug/iir-filter-design.html
- **🟦:** a **filter** keeps the useful frequency range and drops the rest. Two flavors: one keeps the wave's exact shape but is heavier; the other is light and fast but slightly shifts timing. On a watch (must be fast), use the light one; for careful offline shape analysis, use the shape-preserving one. The useful range for the light signal is about 0.5–8 wiggles/second.

### 1.5 Filtering without shifting the timing (`filtfilt`)
- 📘 SciPy `filtfilt` — https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.filtfilt.html
- **🟩:** run the filter forwards then backwards and the timing shift cancels out. Used when the exact wave shape matters.

### 1.6 Measuring a signal's "power" at each frequency (Welch's method)
- 📘 Stanford CCRMA — "Welch's Method" — https://ccrma.stanford.edu/~jos/sasp/Welch_s_Method.html
- **🟩:** chop the signal into overlapping pieces and average them to get a cleaner picture of which frequencies are strong. (Tool: `scipy.signal.welch`.)

### 1.7 Why you "window" a signal (and what leakage is)
- 🎥 Valerio Velardo — "STFT Explained Easily" (~35 min) — https://www.youtube.com/@ValerioVelardoTheSoundofAI
- **🟩:** when you analyze a short chunk, you gently fade its edges (a "window") so you don't get fake smeared frequencies ("leakage").

### 1.8 Frequencies over time (spectrogram)
- 🎥 same Velardo video — a **spectrogram** is a picture of how frequencies change over time; it can be fed to a pattern-finding model (CNN).

### 1.9 Wavelets (better cleaning for changing signals)
- 🎥 Brunton — "Wavelets" (~25 min) — https://www.youtube.com/watch?v=y7KLbd7n75g
- **🟩:** a more flexible tool than plain frequency analysis; good for signals that change over time (like a real heartbeat trace).

### 1.10 Convolution (the math both filters AND CNNs use)
- 🎥 3Blue1Brown — "But what is a convolution?" (~23 min) — https://www.youtube.com/watch?v=KuXjwB4LzSA
- **🟩:** "sliding one pattern across another" — it's how filters clean signals and how CNNs find shapes.

### 1.11 Hands-on in Python (what they may test)
- 📘 SciPy signal tutorial — https://docs.scipy.org/doc/scipy/tutorial/signal.html
- 📘 Real Python "scipy.fft" — https://realpython.com/python-scipy-fft/
- 📘 free book *Think DSP* — https://greenteapress.com/wp/think-dsp/ · code https://github.com/AllenDowney/ThinkDSP (chapters 1–4)

**Memorize this little program (no internet on the day).** It cleans a signal, finds the frequencies, finds the heartbeats, and computes heart rate:
```python
from scipy.signal import butter, filtfilt, find_peaks, welch, savgol_filter
b, a = butter(4, [0.5, 8], btype='bandpass', fs=64)   # build the cleaning filter
y = filtfilt(b, a, x)                                  # clean without shifting timing
f, Pxx = welch(y, fs=64, window='hann', nperseg=256)   # see strength at each frequency
peaks, _ = find_peaks(y, distance=fs*0.4)              # find heartbeats (≥0.4s apart)
hr = 60 * len(peaks) / (len(y)/64)                     # heart rate (beats per minute)
```
**Practice 3 times, last time from memory:** make a noisy wave → clean it → find frequencies → find peaks → compute heart rate. When you can write that without looking, you're 🟦.

---

<a name="s2"></a>
## SECTION 2 — The light sensor: PPG, oxygen, and blood sugar **[LEARN]** 🟩→🟦
*KOS told you to study this. The review paper + Charlton's site ARE the resource — there's no single great video.*

### 2.1 What the light sensor is + the shape of its signal
- 🌐 Peter Charlton — "Understanding PPG" (best hub) — https://peterhcharlton.github.io/project/understanding-ppg/
- 📄 John Allen (2007) — the classic overview — https://iopscience.iop.org/article/10.1088/0967-3334/28/3/R01 (read ~10 pages)
- 📄 Charlton — free chapter on processing the signal — https://peterhcharlton.github.io/publication/ppg_sig_proc_chapter/
- **🟦, be able to explain simply:** a light (LED) shines into the skin; a sensor measures the light that comes back. Blood volume rises and falls with each heartbeat, so the returning light pulses too. The signal has a big steady part (from skin/tissue that doesn't change) and a small pulsing part (the blood with each beat). Different light colors reach different depths: **green** is good for heart rate at the wrist; **red + infrared** are used for oxygen. From this one signal you can get heart rate, oxygen, breathing, and blood-flow strength.

### 2.2 Oxygen from two light colors (SpO2)
- 🌐 Physiopedia — Pulse Oximeter — https://www.physio-pedia.com/Pulse_Oximeter
- **🟩:** red and infrared light are absorbed differently depending on how much oxygen the blood carries; comparing the two gives the oxygen percent.

### 2.3 The full clean-up pipeline for the light signal
- 📄 Charlton chapter + 🧰 NeuroKit2 (a ready-made toolkit) — https://neuropsychology.github.io/NeuroKit/functions/ppg.html
- The steps: clean the signal → find each heartbeat's landmarks (peak, dip) → measure useful shape features.

### 2.4 Removing movement noise
- 📘 ChatPPG — movement-noise filter explained — https://www.chatppg.com/algorithms/lms-adaptive-filter
- **🟩:** use the watch's **motion sensor (accelerometer)** to know when the arm moved, and subtract that noise. During heavy movement even this isn't enough, so **throw out signal chunks that are too messy** (use the signal-quality check). Good line to say: *"movement noise can look exactly like a real change, so I'd gate on signal quality."*

### 2.5 Heartbeat-timing changes (HRV)
- 📘 Marco Altini — "Guide to HRV" — https://medium.com/@altini_marco/the-ultimate-guide-to-heart-rate-variability-hrv-part-1-70a0a392fff4
- The tiny timing differences between beats; a useful health signal. (From the light sensor it's close to, but not exactly, the heart-trace version.)

### 2.6 ⭐ Why reading blood sugar from light is HARD (most likely deep question)
- 📄 review of 106 studies (2025) — https://link.springer.com/article/10.1007/s10462-025-11379-4
- 📄 no-needle sugar review — https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9268854/
- **🟦 — this is where you show real insight. Say:**
  - Blood sugar has **no clear, unique "fingerprint" in the light signal** (unlike oxygen, which clearly changes the color absorption). Its effect is tiny and indirect.
  - So the useful signal is **buried under noise** — movement, skin tone, temperature, hydration, and differences between people.
  - **The biggest trap: making it work on new people.** If you test on the same people you trained on, the model cheats by recognizing them and looks great — then fails on strangers. The fix is the **don't-mix-the-same-person test (subject-wise split)**, and the honest score is lower.
  - Ways to help: use several light colors, re-calibrate per user every couple of months, and use the motion sensor to fight noise.
> Saying the "don't mix the same person" point **before they ask** likely impresses them more than anything else — it's the #1 mistake in this field.

### 2.7 Heart trace basics (ECG) — their other product is heart-related
- 🎥 Ninja Nerd — "ECG Basics" — https://www.youtube.com/@NinjaNerdOfficial (or Khan Academy Medicine). Know the basic spikes (P, QRS, T).

### 2.8 Toolkits & datasets to mention
- 🧰 NeuroKit2 (https://github.com/neuropsychology/NeuroKit), HeartPy, pyPPG.
- 📊 datasets: PPG-DaLiA (wrist signal + motion), BIDMC (signal + breathing), **PPG-BP** (has diabetes labels — closest public match), **PhysioCGM** (light signal + real blood-sugar readings — closest to KOS's actual problem).

---

<a name="s3"></a>
## SECTION 3 — AI for over-time data 🟦
*You know these building blocks; the new part is using them on health signals with medical care.*

### 3.1 The building blocks
- 🎥 1D-CNN for time series — https://www.youtube.com/watch?v=nMkqWxMjWzg · code https://machinelearningmastery.com/how-to-develop-convolutional-neural-network-models-for-time-series-forecasting/
- 🎥 StatQuest — LSTM explained (~21 min) — https://www.youtube.com/watch?v=YCzL96nL7j0
- 📄 TCN (a strong CNN for sequences) — https://arxiv.org/abs/1803.01271
- 📄 DLinear — "Are Transformers really best for forecasting?" — https://arxiv.org/abs/2205.13504 *(good critical-thinking point: sometimes a simple model wins)*
- **🟦, plain version:** a **CNN** finds the shape of each heartbeat; a **transformer** (or TCN) tracks how beats change over time; combining them (CNN → transformer) is what most published health-signal work does.

### 3.2 Always start with a simple baseline (shows maturity)
- 🎥 StatQuest — XGBoost (~26 min) — https://www.youtube.com/watch?v=OtD8wVaFm6E
- A simpler model (like XGBoost) on hand-made features is strong, easy to explain, and needs less data. Saying *"I'd build a simple baseline first, then a deep model"* signals experience.

### 3.3 ⭐ The cheating-data trap (don't mix the same person)
- 📄 Saeb et al. (2017) — shows the score looks ~2× better if you cheat this way — https://academic.oup.com/gigascience/article/6/5/gix019/3737126
- Repeat of Section 2.6 because it matters that much.

### 3.4 Predicting a number vs. a category
Continuous blood sugar = predict a number; low/normal/high = predict a category. Know **why a category score can look good while the number score (MARD) is bad** — KOS reports the easier category number.

### 3.5 Saying "I'm not sure" (uncertainty) — important for a medical device
- 📄 gentle intro to confidence ranges — https://arxiv.org/abs/2107.07511
- Plain idea: when the model isn't confident, it should **hold back the reading** instead of showing a possibly-dangerous number.

### 3.6 Pre-built signal models to bring up (in Test 2)
- 📄 ⭐ **PaPaGei (2025)** — https://arxiv.org/abs/2410.20542 — a model taught on **57,000+ hours** of unlabeled light-signal data; tiny but beats much bigger models. Say: *"I'd start from an open light-signal model like this and build on it"* — it fits KOS's build-from-zero, learn-from-unlabeled-first style.
- 📄 Apple's light-signal + heart-trace models (2024) — https://arxiv.org/abs/2312.05409

---

<a name="s4"></a>
## SECTION 4 — LLMs & image-text models for KOS (your edge) 🟦
*Connect this to KOS's real products: blood-sugar advice, the food-photo→sugar model, the heart product, and the advice (NLP) team.*

> ### ⭐ IMPORTANT REFRAME (from the recruiter call): KOS BUILDS FROM ZERO — they do NOT adjust ready-made models (fine-tune).
> Kai's exact words: *"We don't fine-tune models. We build our own."* So pitch this section accordingly:
> - **Lead with building-from-zero + learn-from-unlabeled-first.** Say: *"With your own labeled and unlabeled health data, I'd first teach a model the general patterns from the unlabeled light-signal data (like PaPaGei), then train it on the labeled study data for the real task."*
> - **Keep the cheap add-on method (LoRA/PEFT) as a comparison, not the headline:** *"Building from zero makes sense for the core model since you own the data; the cheap add-on method is the right tool for small tweaks per device or per group."* Showing you know **both, and when each fits**, is the senior move — and it agrees with Kai instead of arguing.
> - **The data + labeling plan matters as much as the model** (the sensor labels its own data via meal timestamps; use the person-split; handle messy labels). See the System Design doc.
> - The detailed add-on (LoRA) mechanics below are still worth knowing — for the comparison and for Test-2 "make it cheaper" questions — just don't open with them.

### 4.1 Turning health signals into useful advice (their advice team)
- 📄 ⭐ **Google PH-LLM (2025)** — https://www.nature.com/articles/s41591-025-03888-0 · preprint https://arxiv.org/abs/2406.06474 — a language model with a small add-on that **turns ~20 wearable signals into health advice**, scoring higher than human experts on sleep/fitness exams. The template for *"a week of blood-sugar + heartbeat data → personal advice."*
- 📄 **Health-LLM** — https://arxiv.org/abs/2401.06866 — a small, well-trained health model beats a giant general one — evidence that **small + well-trained + runnable wins** in health.
- 📄 **Health agents that write their own code** — https://arxiv.org/abs/2406.06464 — instead of asking the model to "read" raw numbers, have it **write a little program to analyze them** — safer and more accurate for numbers.
- **Key point:** don't feed raw numbers to a language model as plain text (it chops numbers up badly). Instead, use a small "reader" that turns the signal into something the model understands, or have the model write code to crunch the numbers.

### 4.2 Food-photo → sugar (their flagship), in two steps
- **Step 1 — photo → carbs/nutrients:** 📄 Nutrition5k — https://arxiv.org/abs/2103.03375 (predict calories/carbs/fat from a food photo). Note the model **makes up hidden ingredients like oil/sugar** — a real weakness to mention.
- **Step 2 — nutrients + the person → their sugar response:** 📄 ⭐ Zeevi/Segal (2015) — https://www.cell.com/fulltext/S0092-8674(15)01481-6 — 800 people, ~47,000 meals; a **personalized** model predicted after-meal sugar **far better than simple carb-counting**, because *the same food affects different people differently.* This is **why a photo alone isn't enough** and why each user's own sugar history is the secret sauce.
- **Your answer:** photo → estimate carbs → combine with the person's recent sugar trend and history → predict the after-meal curve. The photo is a rough hint; the personalization comes from the sensor data. New users start on a general model and personalize over time.

### 4.3 Practical AI techniques (be ready to use, not just name)
- **The three tools and when to use each:** quick prompting (fast experiments); **grounding the model in trusted documents (RAG — Retrieval-Augmented Generation)** so it quotes real medical guidelines and can be updated without retraining; and training/adjusting the model itself when you need a specific style or a small runnable model.
- **Cheap add-on training (LoRA):** train a tiny add-on instead of the whole model — small, fast, swappable. **QLoRA** = LoRA + shrinking, so you can train a big model on one GPU.
- **Grounding in documents (RAG) reduces made-up answers but doesn't fully stop them** → add safety checks (below).
- **Safety checks for health advice:** only answer in-scope questions → ground answers in guidelines → block dangerous outputs (like drug doses) → always show uncertainty + sources → send risky cases to a human → keep logs. **Never let the model invent an insulin dose.**
- **Running a model on a watch:** shrink it, trim it, or teach a small model to copy a big one; do the routine stuff on the watch and send hard questions to the cloud.

### 4.4 Serving many personalized add-ons cheaply (your ChartDesign edge)
You can run **one base model + many tiny per-user add-ons (LoRA adapters)** on a single GPU instead of many full copies. Tools (vLLM, LoRAX) make this efficient, and you can force the output into a strict, safe format. *KOS use: one base model + a tiny add-on per patient = cheap personalization.*

### 4.5 Likely questions
- **"Turn a week of sugar + heartbeat data into advice"** → the PH-LLM add-on idea + have it write code to analyze numbers + ground in guidelines + safety checks.
- **"Build the food-photo → sugar feature"** → the two-step answer in 4.2; mention the made-up-ingredients weakness and per-user personalization.
- **"Stop the model giving dangerous advice"** → the layered safety checks in 4.3.
- **"Personalize cheaply per user"** → one base model + tiny per-user add-ons (4.4), or per-user training that stays on the device.

### 4.6 Refreshers (only if rusty)
- 🎥 3Blue1Brown — "But what is a Transformer?" — https://www.youtube.com/watch?v=wjZofJX0v4M
- 🎥 Andrej Karpathy — "Let's build GPT" (skim) — https://www.youtube.com/watch?v=kCc8FmEb1nY

---

*(Part 2 below: Section 5 system design for every project, Sections 6–10, and the appendices.)*

<a name="s5"></a>
## SECTION 5 — System design (planning the whole system), for every project 🟦
*Equally important as the signal work. "System design" = planning how all the software pieces fit together to work reliably for lots of users. First a simple recipe, then KOS's product, then your projects.*

### 5.1 A recipe you can use for ANY "design a system" question
Walk these steps out loud, then dig into the one they care about:
1. **What does it need to do, and how well?** (How fast must it answer? How many users? How much data? Can it ever be down?)
2. **Getting the data in** (from the watch/phone to the servers).
3. **Processing the data** (cleaning, turning it into features), and keeping the "training" data and the "live" data identical so the model isn't surprised.
4. **Running the model** (on the watch vs. on servers; auto-grow when busy).
5. **Storing things** (fast storage for recent data, cheaper storage for old data).
6. **When things break** (retries, backups, a backup region, and "fail safely" — e.g., the alarm still works if the cloud is down).
7. **Watching it** (is it fast? is it accurate? is it drifting?).
8. **Privacy & rules** (encrypt data, limit who can see it, follow HIPAA, keep records).
9. **Keeping costs down** (shrink models, cache repeated work, cheap storage for old data).
- 🎥 ByteByteGo — system design — https://www.youtube.com/@ByteByteGo
- 📘 Chip Huyen — *Designing ML Systems* / free MLOps guide — https://huyenchip.com/mlops/

### 5.2 ⭐ KOS's product (Argus), explained simply
Because a low-blood-sugar alarm must be **instant and work without internet**, the **watch itself** runs a small model for the urgent jobs (signal quality, heart rate, oxygen, and the alarm). The **big food-photo model** runs on the phone or cloud (that's where the photo is). The watch sends data to the cloud, where KOS **retrains models nightly on their big computers**, checks each new model passes a **safety bar (safe-zone % on the chart)** before it goes live, and ships updates to watches remotely. Everything is kept private (HIPAA) and follows medical rules (a pre-approved update plan, PCCP). *(The full picture with a diagram is in the System Design doc.)*

### 5.3 Your projects, each framed as "how I'd build it for real"
*Short version here; the full one-page-each version with diagrams is in `4_System_Design_Deep_Dive.md`. Use these to answer "tell me about a system you built."*

- **Sourceable (live world map for 1,500+ journalists in 52+ countries):** real-time updates pushed to users, fast map search, alerts, and a setup that keeps running during failures. → Same shape as KOS's watches sending live data and getting instant alerts.
- **MSCI (reading 100k+ financial documents on Google's cloud, made 99.98% cheaper):** documents flow in → get processed → a **shrunk model** reads them fast and cheap → humans fix the rare mistakes. → Same shape as KOS's data pipeline + cheap, fast model serving + a correction loop for per-user tuning.
- **CLIP Lab (turning 126k posts into summaries for 20+ analysts; 2 hours → 15 minutes):** an end-to-end many-input pipeline — pull facts from images, find the relevant items, summarize, rank by importance. → The template for KOS's food-photo model and their advice (NLP) pipeline.
- **Georgia Tech / Mayo (brain-scan tumor detector, 85%, plus a speed-up from 150 ms to 90 ms):** a medical-image system with strict privacy, careful testing before any clinical use, and the model running quietly alongside doctors first. → KOS's exact medical-safety and approval situation.
- **Phone image model (low-light photo fixer, under 150 ms on a phone):** train → shrink → run on the phone with a fallback. → The blueprint for running KOS's model on a watch within battery limits.
- **ChartDesign (your award-winning project: tiny add-ons turn data into chart designs):** one base model + many small add-ons, with the output forced into a strict format. → Cheap per-user personalization for KOS.
- **ARIA (a 10-helper AI system that ranks security risks):** several AI "helpers" working together, with a full record of every step. → Relevant to a careful, auditable health-advice AI.
- **CSSI (spotting unusual patterns in 10M+ aviation records):** live processing of a huge data stream with alerts and dashboards. → KOS's live "spot a dangerous sugar pattern" detection.
- **Nomura (monitoring trading data, 40% faster incident fixes):** collecting logs, dashboards, and automatic alerts. → KOS's "watch the model and the fleet of watches" layer.
- **MSCI Green CapEx (turning 10k+ records into trustworthy reports):** a careful, checked data pipeline for reporting. → KOS's clinical/regulatory reporting.

### 5.4 Likely "design a system" prompts → which project to lean on
- "Design Argus, watch-to-app" → §5.2.
- "Backend for millions of watches" → lean on MSCI + Sourceable.
- "The food-photo → sugar feature" → lean on CLIP Lab.
- "Ship and monitor a model under medical rules" → lean on Mayo + ARIA's record-keeping + Nomura's monitoring.


### 5.5 ⭐ AWS crash-course (KOS runs on AWS — plain language) 🟦 [LEARN]
> **Why this matters:** a current KOS engineer's profile confirms KOS is on **AWS** — **RDS PostgreSQL** (clinical data), **DynamoDB** (live device data), **EKS** (Kubernetes), containerized CI/CD. So when you design "for real," say it in AWS. Full architectures are in **System Design doc §13**. Below is the plain-words version + the follow-ups they'll likely drill.

**What each KOS-stack service is for (term in brackets):**
- **S3** (object storage) — the big cheap bucket for files, raw data, model files, backups. The thing everything else reads from and writes to.
- **Kinesis** (data stream) — a *live ordered conveyor belt* for sensor data. Keeps order and lets you "rewind" (replay) — needed to rebuild a glucose trace or re-run with a new model.
- **SNS / SQS** (notify / work-queue) — SNS = "shout to many listeners"; SQS = "a to-do line that holds work safely and retries." Neither keeps order or replay → use them for fan-out, *not* the sensor stream.
- **RDS PostgreSQL** (managed SQL database) — *clinical records.* Tables with relationships, exact math, transactions. ✅ KOS uses this.
- **DynamoDB** (managed NoSQL key-value DB) — *live device telemetry.* Super-fast writes at huge scale, no relationships. ✅ KOS uses this.
- **Timestream** (time-series database) — built for "give me this device's last 24 hours." Automatically moves old data to cheaper storage.
- **SageMaker** (the ML platform) — the whole model lifecycle: **Training** (build the model), **Feature Store** (keep inputs identical for training & live use), **Model Registry** (version + approve models), **Endpoint** (serve the model live), **Model Monitor** (watch for the model going stale/drifting), **Neo** (shrink/compile a model for a small device).
- **ECS Fargate vs Lambda** (run containers / run small functions) — **Fargate** = run a normal container with no server to manage (good for long or big jobs, ML servers). **Lambda** = tiny function for short bursts (<15 min). *Cloud Run ≈ Fargate, NOT Lambda.*
- **EKS** (managed Kubernetes) — runs your containers at scale; ✅ KOS uses this. Where you'd self-host vLLM/TGI.
- **AWS IoT Core / Greengrass** (device gateway / edge runtime) — IoT Core = the front door for millions of watches (using MQTT, a lightweight device messaging protocol) with a "device shadow" (last-known state when offline). Greengrass = runs/updates the model *on* the device fleet (OTA).
- **ElastiCache (Redis)** (fast cache) — sub-millisecond short-term memory; also the "backplane" that lets many server copies talk.
- **AWS HealthLake** (managed FHIR store) — clinical data in the health-data standard (FHIR), HIPAA-eligible.
- **KMS** (key manager) — the locks/keys for encryption. **Secrets Manager** holds passwords/keys safely.
- **VPC + PrivateLink** (private network) — keeps service-to-service traffic off the public internet.
- **CloudTrail** (audit log) — immutable "who did what when" → your **21 CFR Part 11** medical audit trail.
- **CloudWatch + X-Ray** (monitoring + tracing) — metrics/alarms + following a request across services.
- **BAA** (Business Associate Agreement) — the signed contract you MUST have with AWS before any patient data (PHI) touches the cloud.

**Quiz yourself — the depth follow-ups they'll ask (answer out loud):**
1. **DynamoDB partition keys / hot partitions.** *Q: why can DynamoDB suddenly slow down?* A: data is split into partitions by the **partition key**; if one key gets most of the traffic (e.g., everyone writing to the same `deviceId` or today's date), that's a **hot partition** — it throttles while others sit idle. *Fix:* pick a high-cardinality key (many distinct values, e.g. `deviceId#timestamp`), or add a random suffix ("write sharding") to spread writes.
2. **Exactly-once vs at-least-once with Kinesis.** *Q: does Kinesis give exactly-once?* A: Kinesis delivery is **at-least-once** (you can see a record twice). You get **effectively exactly-once** by (a) the processor (Flink) using **checkpoints**, and (b) making writes **idempotent** (keyed by a hash, so a repeat write doesn't double-count). Say: "exactly-once is a property of the *whole pipeline*, not the queue alone."
3. **On-device vs cloud inference on AWS.** *Q: where does the glucose model run?* A: the **hypo (low-sugar) alert runs ON the watch, offline** — never a cloud round-trip, and tuned for **recall** (a missed severe low is far worse than a false alarm). Heavy/updatable models (food-photo VLM, insights) run in the cloud on a **SageMaker endpoint or vLLM-on-EKS**. Edge model is compiled with **Neo** and shipped via **Greengrass**.
4. **SageMaker train → register → deploy → monitor.** *Q: walk the MLOps loop.* A: **Train** a model (from scratch — KOS doesn't fine-tune) → **Register** it (version + approval gate) → **safety-check** on a **subject-wise hold-out** (MARD + Clarke/Parkes zones must pass) → **Deploy** (canary/staged OTA under the FDA change-control plan, PCCP) → **Monitor** (Model Monitor + CloudWatch watch drift & Clarke zones) → drift triggers **retrain**. The loop closes.
5. **HIPAA on AWS.** *Q: how do you keep it legal?* A: sign a **BAA** with AWS first; encrypt everything with **KMS** (at rest) + TLS (in transit); isolate with **VPC + PrivateLink**; audit with **CloudTrail** (21 CFR Part 11); store clinical data in **HealthLake (FHIR)**; least-privilege **IAM**. Only use **HIPAA-eligible** services.

**The two lines that prove you know KOS specifically:**
- "**RDS for clinical, DynamoDB for telemetry**" — relational/consistent vs. high-write key-value. (This is exactly their split.)
- "**Ship only if the subject-wise hold-out passes the Clarke-grid safety bar**" — gate on safety zones with a person-out split, not plain accuracy; halt the OTA if Zone D rises.

**Honesty (unchanged):** non-invasive PPG glucose is unsolved (worst in the low range; Dexcom G7 ~8.2% MARD is the bar); don't repeat KOS's unverified accuracy/funding/FDA/Stanford claims; lead with your **ASONAM 2023 (2nd Best Paper)**; use **MARD + Clarke/Parkes**, and say the **subject-wise split** unprompted.

---

<a name="s6"></a>
## SECTION 6 — Shrinking models to run on small devices **[REVIEW]** 🟦 (your superpower)
*This is your strength — package it in clear words.*
- **Shrink it (quantization):** use simpler numbers → about 4× smaller, 2–4× faster, ~30% less battery, with almost no accuracy loss. (Your real win: 150 ms → 90 ms.) Two ways: shrink after training (fast), or train it to expect shrinking (more robust). 📘 https://pytorch.org/blog/quantization-in-practice/
- **Trim it (pruning):** remove parts the model doesn't really use. 📘 https://docs.pytorch.org/tutorials/intermediate/pruning_tutorial.html (KOS's ML lead has published on this — speak to it as a peer.)
- **Teach a small model to copy a big one (distillation):** 📘 https://docs.pytorch.org/tutorials/beginner/knowledge_distillation_tutorial.html · 🎥 https://www.youtube.com/watch?v=l44uC7jfnvY
- **Where it runs:** tools that run models on phones/watches (ONNX Runtime Mobile, TensorFlow Lite), plus the tiny chips inside wearables.
- 🎓 Harvard's free "TinyML" course (AI on tiny devices) — https://www.edx.org/learn/machine-learning/harvard-university-fundamentals-of-tinyml
- **Always frame it as a trade-off:** speed vs. battery vs. accuracy vs. memory. That's the language KOS speaks.

---

<a name="s7"></a>
## SECTION 7 — Stats & medical scores 🟩→🟦
### 7.1 General stats **[REVIEW]**
- 🎥 StatQuest — Confidence Intervals (~7 min) — https://www.youtube.com/watch?v=TqOeMYtOc1w
- 🎥 StatQuest — ROC/AUC (~16 min) — https://www.youtube.com/watch?v=4jRBRDbJemM
- 🎥 3Blue1Brown — Bayes' theorem (~15 min) — https://www.youtube.com/watch?v=HZGCoVF3YvM
- **The "rare event" trap (worth knowing):** even a very sensitive alarm gives lots of false alarms when the thing it's catching is rare. Example: if a low-sugar alarm is 93.5% sensitive and low sugar is only 5% common, **only about 1 in 3 alarms is real.** This is why a "high accuracy" claim can be misleading.

### 7.2 ⭐ Medical scores **[LEARN]** 🟦 (memorize these — very likely tested)
- **Accuracy score (MARD):** average % the sensor is off from a lab test. **Lower is better; under 10% is good** (top sensors are ~8%). Worked example: readings of (100 vs 90), (150 vs 160), (80 vs 100) → off by 11.1%, 6.25%, 20% → average **12.45%.**
- **Safety chart (Clarke / Parkes Error Grid):** plot the sensor's reading against the true value; **zones A and B = safe; C, D, E = dangerous decision.** It checks danger, not just closeness.
- **Agreement plot (Bland-Altman):** shows the average gap between the sensor and the truth, and how wide that gap spreads. 🎥 https://www.youtube.com/watch?v=kTM_mvG0Cak
- ⚠️ **A common rule to state correctly (shows real knowledge):** the standard for blood-sugar meters wants **99% of readings in the safe zones (A+B)** of the chart — don't confuse that with the separate "95% within a tighter band" rule.

---

<a name="s8"></a>
## SECTION 8 — Coding practice (DSA) **[REVIEW]** 🟦
*Trial is CLOSED-BOOK (no devices — confirmed by KOS policy doc). "Solved" = can write it from a blank editor, from memory. Coding is framed as "practical implementation," and signal processing is a listed task → moving-average/windowing/peak-finding are most likely. DSA is a "don't-trip" area, not where you win — drill the set below to fluency, don't expand it.*
**Practice site:** 🎥 NeetCode — https://neetcode.io/practice · all links also on leetcode.com

### ⭐ 8.0 FINALIZED SCOPE (Wed+Thu) — this is the whole DSA plan
**🔴 = must drill to fluency · 🟡 = if time (drop first if squeezed)**

| # | Day | Problem | Pattern | Pri | Link |
|---|-----|---------|---------|-----|------|
| 1 | Wed | Contains Duplicate | Hashing warm-up | 🔴 | https://leetcode.com/problems/contains-duplicate/ |
| 2 | Wed | Two Sum | Hash map (canonical) | 🔴 | https://leetcode.com/problems/two-sum/ |
| 3 | Wed | Valid Anagram | Hash count | 🟡 | https://leetcode.com/problems/valid-anagram/ |
| 4 | Wed | Valid Palindrome | Two pointers (opposite ends) | 🔴 | https://leetcode.com/problems/valid-palindrome/ |
| 5 | Wed | Two Sum II (sorted) | Two pointers | 🔴 | https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/ |
| 6 | Wed | Best Time to Buy/Sell Stock | Sliding window (disguised) | 🔴 | https://leetcode.com/problems/best-time-to-buy-and-sell-stock/ |
| 7 | Wed | ⭐ Maximum Average Subarray I | Fixed-window moving average | 🔴 **TOP** | https://leetcode.com/problems/maximum-average-subarray-i/ |
| 8 | Wed | Longest Substring Without Repeating | Variable sliding window | 🔴 | https://leetcode.com/problems/longest-substring-without-repeating-characters/ |
| 9 | Thu | Binary Search | Binary search (plain) | 🔴 | https://leetcode.com/problems/binary-search/ |
| 10 | Thu | Search Insert Position | First index ≥ target (lower bound) | 🔴 | https://leetcode.com/problems/search-insert-position/ |
| 11 | Thu | Valid Parentheses | Stack | 🔴 | https://leetcode.com/problems/valid-parentheses/ |
| 12 | Thu | Min Stack | Stack with state | 🟡 | https://leetcode.com/problems/min-stack/ |
| 13 | Thu | Reverse Linked List | Pointer manipulation | 🟡 | https://leetcode.com/problems/reverse-linked-list/ |
| 14 | Thu | Merge Two Sorted Lists | Pointer manipulation | 🟡 | https://leetcode.com/problems/merge-two-sorted-lists/ |
| 15 | Thu | Climbing Stairs | 1-D DP (the one to know) | 🟡 | https://leetcode.com/problems/climbing-stairs/ |

**From-scratch (no library, plain Python) — your "glucose-ML coder" proof, not on LeetCode:**

| # | Day | Write from scratch | Why it matters |
|---|-----|--------------------|----------------|
| F1 | Wed | Moving-average smoother over an array | The windowing in your Argus pipeline; ties to #7 |
| F2 | Thu | Peak-finder (local maxima in a signal) | Heartbeat/spike detection in PPG |
| F3 | Thu | Clarke-grid zone check (pred vs true glucose → A–E) | Proves glucose safety eval, not just LeetCode |

**Finish line (all from a blank editor):** fixed sliding window (#7) · two pointers (#4/#5) · hashing (#1/#2) · binary search + lower-bound (#9/#10) · F1+F2+F3. Hit these cold = DSA-ready.

---

### 8.1 Extended bank (OPTIONAL — only if you somehow have spare time; NOT required)
*The original wider list. The 8.0 set above is the real scope; this is just extra reps.*
**Old practice link:** https://neetcode.io/roadmap

**Group 1 — signal/stream-flavored (do all):** Moving Average from Data Stream · Maximum Average Subarray I · Sliding Window Maximum · Sliding Window Median · Subarrays size K avg ≥ threshold · Maximum Subarray · Max Consecutive Ones III · Design Hit Counter. *(Direct links in the practice site above; all are on leetcode.com by the same names.)*
*Also write from scratch:* a moving-average smoother, a running average + spread, a peak-finder, and the safety-chart (Clarke) zone check.

**Group 2 — arrays/lookups/two-pointers:** Two Sum · Contains Duplicate · Valid Anagram · Group Anagrams · Top K Frequent Elements · Product of Array Except Self · Two Sum II · 3Sum · Container With Most Water · Best Time to Buy/Sell Stock.

**Group 3 — moving windows (text) + stacks/queues:** Longest Substring Without Repeating · Minimum Window Substring · Find All Anagrams · Permutation in String · Valid Parentheses · Min Stack · Queue using Stacks.

**Group 4 — recursion/simple DP/search (light):** Climbing Stairs · House Robber · Coin Change · Reverse Linked List · Koko Eating Bananas · Binary Search.

**What matters most for an ML/research day:** moving-window problems (just like windowed signal math) and lookup-table problems. Be ready to connect a moving-window solution to "moving average / peak detection on the light signal."

---

<a name="s9"></a>
## SECTION 9 — Day-by-day study plan (~2.5 weeks; squeeze to fit)
| Day | Focus | Sections | Coding |
|---|---|---|---|
| 1–2 | Frequencies (the idea) | 1.1–1.3 | Group 1: 1–3 |
| 3–4 | Signal hands-on | 1.4–1.11 (write the clean→frequencies→peaks program) | Group 1: 4–8 |
| 5–6 | Light sensor basics | 2.1–2.3 | Group 2: 9–13 |
| 7 | Why sugar is hard + heart trace | 2.4–2.7 (**the "don't mix the same person" point**) | Group 2: 14–18 |
| 8–9 | AI for signals | 3.1–3.6 (the cheating trap; PaPaGei); build a clean person-split pipeline | Group 3: 19–22 |
| 10–11 | **System design** | 5.1–5.4 (redraw the Argus plan + ≥3 of your project plans from memory) | Group 3: 23–25 |
| 12 | **LLMs / image-text for KOS** | 4.1–4.6 (PH-LLM, food-photo, safety checks, per-user add-ons) | Group 4: 26–28 |
| 13 | Stats + scores + shrinking | 7.1–7.2, 6 (do MARD + agreement-plot + the rare-event math by hand) | Group 4: 29–31 |
| 14 | Practice run | A timed 4-hour mock (coding + a signal task + a system design + an AI design + stats); say your "tell me about your work" answer out loud | redo weak ones |

**You're ready when you can:**
- ✅ Write the clean→frequencies→peaks→heart-rate program from memory.
- ✅ Explain the 4 reasons sugar-from-light is hard + the "don't mix the same person" fix, unprompted.
- ✅ Sketch the Argus plan in 3 minutes and connect each box to one of your projects.
- ✅ Give the "how I'd build it for real" version of ≥3 of your projects with simple diagrams.
- ✅ Explain the food-photo two-step plan and the Zeevi "same food, different people" point.
- ✅ Compute MARD and the agreement-plot by hand, and state the "99% in safe zones" rule.
- ✅ Solve a medium moving-window coding problem cleanly, no hints.

---

<a name="s10"></a>
## SECTION 10 — On the day
- 8 hours, no phone → bring stamina, eat the provided lunch, take short breaks.
- **Show your thinking and use exact words** — their grading rewards visible reasoning over just a final answer.
- **Name real tools and your real numbers** ("a fast map database with location search," "99.98% cheaper," "150 → 90 ms," "126k posts," "10M records") — not "a database."
- Stuck? Say your assumptions and think out loud — a reasoned partial answer beats a blank.
- **For KOS, bring up the medical-rules layer on your own** (safe-zone tracking, pre-approved update plan, privacy) — most candidates forget it; it's the hardest, most impressive part.
- **Don't claim you "know" they use Blackwell computers** — Kai told you; just reference it naturally.
- **If pushed on scale, be honest:** "at internship scale we ran X; to serve millions I'd grow it to Y."
- In the 1-hour test, **go deep on shrinking/AI-design/many-input models** — bring up PaPaGei, PH-LLM, and your own model-shrinking wins.
- Bring printed receipts; keep travel under your cap.

---

<a name="sa"></a>
## APPENDIX A — Best all-in-one resources (build your plan on these)
1. Brunton — Fourier playlist → Section 1 — https://www.youtube.com/@Eigensteve/playlists
2. Charlton — light-sensor (PPG) hub → Section 2 — https://peterhcharlton.github.io/
3. StatQuest → Sections 3 & 7 — https://www.youtube.com/@statquest
4. NeetCode → Section 8 — https://neetcode.io/roadmap
5. Harvard TinyML → Section 6 — https://www.edx.org/learn/machine-learning/harvard-university-fundamentals-of-tinyml
6. Chip Huyen — *Designing ML Systems* / MLOps → Section 5 — https://huyenchip.com/mlops/

---

<a name="sb"></a>
## APPENDIX B — Your work → KOS need (say these out loud)
| Your work | What it proves to KOS |
|---|---|
| Shrinking models (150 → 90 ms) | you can run a model on a watch within speed/battery limits |
| Phone image model under 150 ms | hard real-time on a wrist device |
| MSCI: 100k+ docs, fast, 99.98% cheaper | data pipelines + cheap, fast serving at scale |
| Many-input AI for 20+ analysts | the food-photo + signal + history problem |
| Sourceable: 1,500+ users, 52+ countries | reliable, real, live software at scale |
| Brain-scan tumor model (Mayo) | medical AI that doctors must trust + careful testing |
| ChartDesign (award-winning, tiny add-ons) | cheap per-user personalization (and the contrast to build-from-zero) |
| ARIA (10-helper AI + full records) | careful, auditable health-advice AI |
| CSSI: spotting patterns in 10M+ records | live "dangerous sugar pattern" detection |
| Published paper (ASONAM 2023, 2nd Best Paper) | you do real, recognized research — your strongest verified credential |

---

<a name="sc"></a>
## APPENDIX C — 🧮 EQUATIONS & CALCULATIONS EXPLAINED (for total beginners)
*Every formula you might meet, explained piece by piece. For each: the formula, what each symbol means, what it actually does, and why we bother. Read the words; the symbols are just shorthand.*

### C1. Heart rate from the signal (the code you memorized)
**`hr = 60 * number_of_peaks / (length_of_signal_in_seconds)`**
- **What each part is:** *peaks* = the heartbeats you found (the tall spikes in the cleaned signal); *length in seconds* = how long your recording was.
- **What it does:** counts beats, divides by how many seconds you watched → beats per second, then ×60 → **beats per minute.**
- **Why:** that's literally what "heart rate" means — beats per minute. Example: 20 beats in 15 seconds → 20/15 = 1.33 per second → ×60 = **80 bpm.**
- **The peak-finding trick `distance = fs*0.4`:** *fs* = readings per second. This says "two heartbeats can't be closer than 0.4 seconds apart," which blocks counting one beat twice. (0.4 s apart = max 150 bpm, a sane ceiling.)

### C2. Finding the frequencies (the Fourier transform)
**`X[k] = Σ x[n] · e^(−2πi·kn/N)`**  *(you do NOT need to compute this by hand — just explain it)*
- **What each part is:** *x[n]* = your signal's value at each moment *n*; *N* = how many readings total; *k* = a particular wave-speed (frequency) you're testing for; *X[k]* = "how much of that wave-speed is in the signal"; the *e^(...)* part is just the math for "a wave at speed k"; *Σ* means "add up over all the readings."
- **What it does:** for each possible wave-speed, it measures how strongly that speed shows up in your signal.
- **Why:** because a strong spike at, say, ~1.3 waves/second *is* the heartbeat. Turning a messy wiggle into "which speeds is it made of" is how you read heart rate, breathing, etc. The **FFT** is just the fast way to compute this.

### C3. How fast to sample (Nyquist rule)
**`sampling rate ≥ 2 × (fastest frequency you care about)`**
- **What each part is:** *sampling rate* = readings per second (Hz); *fastest frequency* = the quickest wiggle you need to capture.
- **What it does:** sets the minimum reading speed.
- **Why:** if you sample too slowly, fast wiggles get **mistaken for slow ones** (the "aliasing" trap) and your data lies. Heart-rate wiggles top out around 4/second, so sampling at ≥8/second is the bare minimum; real watches use 25–128 to be safe.

### C4. The cleaning filter's range (bandpass cutoffs in Hz)
**`bandpass 0.5–8 Hz`**
- **What each part is:** the two numbers are the low and high **cutoffs** — the slowest and fastest wiggles you keep.
- **What it does:** keeps wiggles between 0.5 and 8 per second; throws away slower drift (like the signal slowly sliding) and faster noise.
- **Why:** the useful heart information lives in that band; everything outside is mostly junk. (Heart-rate-only work sometimes narrows to ~0.5–4 Hz.)

### C5. How light passes through tissue (Beer–Lambert law)
**`A = ε · c · d`**
- **What each part is:** *A* = how much light is absorbed; *ε* ("epsilon") = how strongly a substance absorbs that color of light; *c* = how much of the substance is present (concentration); *d* = how far the light traveled through it (path length).
- **What it does:** says absorption goes up if the substance absorbs strongly, there's more of it, or the light travels farther.
- **Why:** it's the physics behind the whole light sensor — more blood in the tissue (each heartbeat) → more absorption → the signal pulses. It's also why oxygen and (hopefully) sugar can be read from how light is absorbed.

### C6. The pulsing vs. steady part of the signal (AC, DC, perfusion index)
**`perfusion index = AC / DC`**
- **What each part is:** *AC* = the small **pulsing** part of the light signal (the blood that surges with each beat); *DC* = the big **steady** part (skin, bone, non-pulsing tissue that doesn't change).
- **What it does:** measures how strong the pulse is compared to the steady background.
- **Why:** a higher ratio means a stronger, cleaner pulse (good signal); a tiny ratio means weak blood flow or a bad sensor contact. Dividing by DC also **cancels out** differences in skin/tissue so you can compare fairly.

### C7. Oxygen from two light colors (ratio-of-ratios → SpO2)
**`R = (AC/DC)_red ÷ (AC/DC)_infrared`**, then **`SpO2 ≈ 110 − 25 × R`**
- **What each part is:** you compute the pulse-strength ratio (AC/DC, from C6) separately for **red** light and **infrared** light, then divide one by the other to get *R*. The second formula turns *R* into an oxygen percentage.
- **What it does:** compares how the two colors are absorbed; oxygen-rich and oxygen-poor blood absorb red vs. infrared differently, so that comparison reveals oxygen level.
- **Why:** it's how every pulse oximeter (the hospital finger clip) works. The "110 − 25R" is a simple textbook approximation; real devices use a calibration table built from volunteer data. (Dividing by DC first is what makes it work across different people/skin.)

### C8. Removing movement noise (the LMS adaptive filter)
**`w(n+1) = w(n) + 2 · μ · e(n) · x(n)`**
- **What each part is:** *w* = the filter's current "guess" of how movement corrupts the signal; *x(n)* = the motion-sensor reading right now (how the arm moved); *e(n)* = the leftover error (what's still wrong after subtracting the guess); *μ* ("mu") = a small step size that controls how fast it learns.
- **What it does:** nudges its guess a little each step, using the motion sensor as a reference, until it can subtract the movement noise from the light signal.
- **Why:** arm movement creates fake wiggles that look like heartbeats. Because the motion sensor knows when you moved, the filter can learn that noise and remove it. (A bigger *μ* learns faster but is jumpier; smaller is slower but steadier.)

### C9. Heartbeat-timing measures (HRV: RMSSD, SDNN, LF/HF)
- **RMSSD** = take the time gap between each pair of beats, see how much each gap differs from the next, square those differences, average them, square-root it. **Plain version:** "on average, how much does each beat-to-beat gap jump around?" Bigger = more variability.
- **SDNN** = the standard deviation (spread) of all the beat-to-beat gaps. **Plain version:** "how spread out are the gaps overall?"
- **LF band 0.04–0.15 Hz, HF band 0.15–0.40 Hz** = "low-frequency" vs "high-frequency" rhythms in how the heart rate rises and falls. **Why:** these reflect the nervous system (stress vs. rest); a health signal. You don't compute these by hand — a toolkit does — but know what they mean.

### C10. Accuracy score for sugar sensors (MARD)
**`MARD = average of ( |sensor − lab| ÷ lab ) × 100%`**
- **What each part is:** *sensor* = the device's reading; *lab* = the true value from a blood test; *|...|* means "ignore the minus sign, just the size of the gap"; you do this for many readings and average them.
- **What it does:** for each reading, finds the percentage error, then averages all those percentages.
- **Why:** it's the standard report card for blood-sugar sensors. **Lower = better; under 10% is good.** Worked example: readings of (100 vs 90), (150 vs 160), (80 vs 100) → errors 10/90=11.1%, 10/150=6.25%, 20/80=20% → average = **12.45%.** (Dividing by the true value makes a 10-unit error count more when sugar is low, which is the dangerous zone — sensible.)

### C11. Plain "how far off" scores (MAE and RMSE)
- **MAE (Mean Absolute Error)** = average of the plain gap sizes |prediction − truth|. Simple "typical miss."
- **RMSE (Root Mean Squared Error)** = square the gaps, average, square-root. Same idea but **punishes big misses more** than small ones.
- **Why:** quick ways to score a number-predicting model. RMSE is common; for blood sugar, MARD and the safety chart matter more.

### C12. Agreement plot (Bland–Altman): bias and limits
**`bias = average(sensor − truth)`**, **`limits = bias ± 1.96 × SD`**
- **What each part is:** *bias* = on average, does the sensor read high or low? *SD* = how much the gap varies; *1.96* is the standard "covers 95% of cases" multiplier; *limits* = the band that 95% of the gaps fall inside.
- **What it does:** shows both a consistent offset (bias) and how wide the scatter is.
- **Why:** "average error" hides things — a sensor could average out to zero while swinging wildly. Bland–Altman shows the swing. Worked example: gaps of +10, −10, −20 → bias = −6.67, SD = 15.28 → limits = (−36.6, +23.3). A band that wide means you couldn't safely dose insulin from it.

### C13. The rare-event alarm trap (Bayes / PPV)
**`chance an alarm is real = (Se × prev) ÷ ( Se × prev + (1−Sp) × (1−prev) )`**
- **What each part is:** *Se* (sensitivity) = how often the alarm catches a real low (e.g., 0.935 = 93.5%); *Sp* (specificity) = how often it correctly stays quiet when sugar is fine; *prev* (prevalence) = how common low sugar actually is (e.g., 0.05 = 5% of the time); *1−Sp* = the false-alarm rate; *1−prev* = how often sugar is fine.
- **What it does:** combines "how good the alarm is" with "how rare the event is" to find **how often an alarm is actually correct (PPV — Positive Predictive Value).**
- **Why:** people wrongly assume a "93.5% sensitive" alarm is right 93.5% of the time. Plug in the numbers: (0.935×0.05) ÷ (0.935×0.05 + 0.10×0.95) ≈ **0.33 → only ~1 in 3 alarms is real.** This is why a high "accuracy" headline can be misleading, and why you weight things by how rare the event is.

### C14. Sensitivity vs. specificity (plain)
- **Sensitivity** = of all the real lows, what fraction did the alarm catch? (Catches the dangerous cases.)
- **Specificity** = of all the fine readings, what fraction did the alarm correctly leave alone? (Avoids false alarms.)
- **Why:** for a hypo alarm you want **high sensitivity** (never miss a real low) even at the cost of some false alarms — missing a low is the dangerous failure.

### C15. Confidence interval (how sure is an average?)
**`average ± 1.96 × (spread ÷ √(number of samples))`**
- **What each part is:** *spread* (standard deviation) = how varied the data is; *√(n)* = square root of how many samples; *1.96* = the "95% sure" multiplier.
- **What it does:** gives a range you're 95% confident the true average sits in.
- **Why:** more samples (bigger *n*) → narrower range → more certainty. It's how you say "our accuracy is 8% ± 1%" honestly instead of pretending one number is exact.

### C16. What the model tries to minimize (loss functions, in plain words)
- **Huber loss** = "punish small errors gently and big errors firmly, but don't let one crazy outlier dominate." Good for predicting the blood-sugar number.
- **Cross-entropy loss** = the standard score for "did you pick the right category?" (low/normal/high). Punishes confident-but-wrong guesses hardest.
- **Focal loss** = cross-entropy tweaked to **focus on the rare, hard cases** (like rare heart-failure flare-ups) instead of being swamped by the common easy ones.
- **Why:** the "loss" is the thing training pushes down. Choosing the right one is how you make the model care about the clinically important thing (e.g., weighting dangerous low-sugar mistakes the most).

### C17. "How similar are two things?" (cosine similarity — used for the >0.9 dedup)
**`similarity = (A · B) ÷ (size of A × size of B)`**, result between −1 and 1
- **What each part is:** *A* and *B* are two items turned into lists of numbers ("embeddings"); *A·B* multiplies and sums them; dividing by their sizes makes it a fair score from −1 (opposite) to 1 (identical).
- **What it does:** measures whether two items "point the same way," i.e., mean the same thing.
- **Why:** in the summarization pipeline you drop near-duplicate posts when similarity **> 0.9** (almost identical). It's also how search/RAG finds "the most relevant document."

### C18. Shrinking a model (quantization — the idea, not a formula)
- **What it is:** storing the model's numbers with fewer digits — e.g., **INT8** = whole numbers from −128 to 127 instead of long decimals.
- **What it does:** makes the model about **4× smaller and 2–4× faster**, using less battery, with usually under 1% accuracy loss.
- **Why:** a watch has tiny memory and a small battery, so you trade a sliver of accuracy for big savings — your real win was 150 ms → 90 ms this way.

> **Bottom line:** if asked to "compute" something on the day, it'll almost certainly be **MARD (C10), the agreement plot (C12), or the rare-event alarm chance (C13)** — practice those three by hand. The rest you mainly need to *explain*, not calculate.

---



Master this chain and you cover everything they listed — coding, signal work, system design, AI/LLMs, and the deep area that wins offers.
