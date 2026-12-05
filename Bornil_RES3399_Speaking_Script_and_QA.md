# RES 3399 Final Oral Presentation — Speaking Script & Q&A Guide (v2)

**Title:** Closed-Loop Bio-Adaptive Rest Frames: Eye-Tracking-Driven Cybersickness Mitigation Preserving Fine-Motor Precision and Spatial Recall in VR Laparoscopic Simulation  
**Presenter:** Tamjid Islam Bornil (Department of Computer Science, Texas State University)  
**Faculty Mentor:** Dr. Isayas Berhe Adhanom (Director, XPI Lab)  
**Target Speaking Time:** ~7 minutes (Slides 1–13) + 3–5 minutes Q&A (Slides 14–15)  
**Aligned With:** `Bornil_RES3399_Proposal_Presentation.html` (15 slides, interactive v2)

---

## Live Delivery Pacing Checklist
- **0:00 – 1:30** | Slides 1–3 (Opening Hook, Sensory Conflict, Research Gap + Interactive Wipe Demo)
- **1:30 – 2:45** | Slides 4–5 (Closed-Loop Vision, RQs/Hypotheses & Live 60fps Surgical Simulator)
- **2:45 – 4:35** | Slides 6–8 (90 Hz Eye Signals, 3-Module Pipeline + FLS Hotspots, N=36 Study & Ethics)
- **4:35 – 5:45** | Slides 9–10 (Statistical Plan & TOST Bounds, Anticipated Spring 2027 Outcomes)
- **5:45 – 7:00** | Slides 11–13 (Real-World Impact & Mitigations, 15-Week Timeline, Closing "So What?")
- **7:00 – 11:00** | Slides 14–15 (References & Q&A Defense)

> **Presenter Tip:** Click the top timer (`⏱ 00:00 / 07:00`) or press **`T`** right as you start speaking. Press **`N`** to show/hide cue cards, **`Q`** for instant Q&A answers, and use **Right/Left Arrow** keys to step through slides.

---

### Slide 1 — Cover: Stop VR Sickness. Keep Surgical Vision. `[0:00 – 0:25]`
"Good morning everyone! Imagine putting on a VR headset as a surgical resident to rehearse a delicate procedure—and within five minutes, your stomach flips so badly you have to rip the headset off. Today I’ll share my proposal with Dr. Adhanom’s XPI Lab at Texas State University on using real-time eye tracking to stop VR cybersickness **without blinding the surgeon’s hands**."

---

### Slide 2 — Opening & Background: Why Does Virtual Surgery Make Trainees Sick? `[0:25 – 0:55]`
*(Optional live click: hit `⚡ Pulse Clash` during your sentence on sensory conflict)*
"Virtual reality training genuinely transfers to better performance in real operating rooms (Seymour et al., 2002). The bottleneck is sensory conflict: when a virtual endoscope glides inside a body cavity, your eyes scream 'we’re moving fast!' while your inner ear sitting in a chair says 'we aren’t moving at all' (Reason & Brand, 1975). That mismatch triggers nausea, sweating, and eye strain—forcing many trainees to quit early."

---

### Slide 3 — The Gap: Current Fixes Blind the Surgeon `[0:55 – 1:30]`
*(Live interactive action: slowly drag the cyan Wipe slider across the canvas)*
"To stop nausea, current fixes shrink the user's screen into a dark tunnel or freeze a static border whenever camera speed exceeds **0.5 m/s** (Fernandes & Feiner, 2016; Nie et al., 2025). As you can see when I drag this comparison slider: on the left, rigid speed switches act blindly and block the peripheral view—hiding surgical tools, nearby organs, and vital-sign monitors. Meanwhile, machine-learning models using eye data only classify sickness **offline after the session ends**, instead of protecting the user live."

---

### Slide 4 — Purpose, Questions & Predictions: The Closed-Loop Goal `[1:30 – 2:05]`
"Our goal is to connect your eyes directly to the graphics engine in a real-time loop. We ask two core questions:
1. **RQ1:** Can eye-driven edge stabilization suppress cybersickness **without hurting millimeter surgical precision or 3D spatial memory**?
2. **RQ2:** Can real-time eye signals warn us of rising strain **before** a trainee even feels nauseous?

We predict our Bio-Adaptive system will match fixed tunnels in sickness relief (**H1**), keep precision statistically tied within **±1.0 mm** (**H2**), and predict sickness onset at least **45 seconds early** (**H3**)."

---

### Slide 5 — Live 60 fps Interactive Endoscope Demo `[2:05 – 2:45]`
*(Live interactive action: click **`A: Control`**, then **`B: Fixed Tunnel`**, then **`C: Bio-Adaptive`**, or drag the RTDI strain slider up and down)*
"Let’s watch how all three modes behave live at 60 frames per second!
- In **A (Control)**, the view stays wide open, but fast peripheral motion sparks nausea.
- In **B (Fixed Tunnel)**, the moment speed exceeds 0.5 m/s, dark borders snap shut right across the vital monitor and side organ.
- In **C (Bio-Adaptive)**, when your eye strain index (**RTDI**) stays calm, the view stays crystal clear; only when strain rises does a gentle, curved edge frame fade in—keeping your central surgical zone and hand tools unobstructed."

---

### Slide 6 — How Your Eyes Warn Us First (90 Hz Telemetry) `[2:45 – 3:25]`
"Why eye tracking instead of skin sweat or heart-rate sensors? Skin conductance and heart sensors lag behind nausea by **10 to 30 seconds**. Modern VR headsets already include infrared eye trackers running at **90 Hz** under 1-degree accuracy (Adhanom et al., 2020b). In plain terms, our **3-second sliding window** reads three involuntary signals in under a second:
1. **Pupil Wobble (PUI):** microscopic autonomic dilation jitter—after subtracting bright lamp glare in real time;
2. **Gaze Wander (BCEA):** loss of steady focus area; and
3. **Rapid Eye Jumps:** sudden high-speed saccades above 300°/s."

---

### Slide 7 — Proposed System & Surgical Testbed (Interactive FLS Task) `[3:25 – 4:00]`
*(Live interactive action: click Hotspot pins **`1`**, **`2`**, **`3`** on the FLS illustration)*
"Here is our three-module Unity pipeline:
- **Module 1** streams 90 Hz eye metrics into a normalized strain score called **RTDI** from 0 to 1.
- **Module 2** feeds that RTDI score into a smooth **HLSL GPU shader**—no sudden snapping.
- **Module 3** evaluates performance inside the **FLS Peg-Transfer Drill**, moving 6 rubber rings across 12 pegs while four peripheral anatomical beacons test incidental 3D memory (click pins 1–3 here to inspect each component)."

---

### Slide 8 — Proposed User Study (`N = 36`) & Ethics Protocol `[4:00 – 4:35]`
*(Optional live click: select **Row 1 / Row 2 / Row 3** above the Latin Square table)*
"We will recruit **N = 36 healthy adults** at Texas State University—exceeding our G*Power requirement of 30—using a **3×3 rotated Latin Square** within-subjects design so every person tries all three modes (Control, Fixed Tunnel, Bio-Adaptive) in balanced order across three 6-minute blocks. Between blocks, participants take **15-minute mandatory rest breaks**. Under TXST IRB Expedited Review, we ask a verbal Fast Motion Sickness score (0–20) every 60 seconds and immediately halt a trial if discomfort hits **10 or above**."

---

### Slide 9 — Planned Statistical Analysis `[4:35 – 5:10]`
"Every metric maps cleanly to an exact statistical test in Python and R:
- **Cybersickness (SSQ & FMS):** Friedman test and Linear Mixed-Effects Models to prove significant reduction vs. Control (**H1**).
- **Early Warning (RTDI vs. FMS):** Cross-correlation lag analysis and ROC curves to verify our **≥ 45-second** warning horizon (**H3**).
- **Surgical Skill (Precision & 3D Recall):** Repeated-Measures ANOVA plus **TOST Equivalence Testing** within a strict **±1.0 mm** clinical bound to formally prove Bio-Adaptive preserves hand precision (**H2**)."

---

### Slide 10 — Anticipated Outcomes (Spring 2027 Targets) `[5:10 – 5:45]`
"Remember, this is a **proposed study**, so these charts show our anticipated Spring 2027 outcomes: we expect **Bio-Adaptive** to match Fixed Tunnel’s sickness relief while keeping Unrestricted Control’s sub-millimeter tool accuracy and high peripheral 3D recall—crossing our RTDI warning threshold (**≥ 0.65**) at least **45 seconds before** verbal sickness rises."

---

### Slide 11 — Broader Impact & Built-In Safeguards `[5:45 – 6:15]`
"Why does this matter beyond one lab course? Creating a real-time, eye-aware graphics shield unlocks safer training across **robotic surgery, endoscopy, flight simulation, and medical imaging**—and we plan an open-source MIT software release. And we designed safeguards upfront: frame-by-frame brightness compensation removes lamp glare artifacts, 60-second personal baselines adapt to each user, and Latin Square randomization + 15-minute washouts eliminate fatigue bias."

---

### Slide 12 — Proposed 15-Week Timeline (Spring 2027 RES 4399) `[6:15 – 6:35]`
"Everything fits comfortably into Spring 2027’s 15-week **RES 4399** semester: we complete IRB submission over Winter Break, build and calibrate the 90 Hz shader in Weeks 1–3, validate the FLS task with an `N = 5` pilot in Weeks 4–5, finish all `N = 36` data collection by mid-semester, and present findings at the **TXST Undergraduate Research Conference** and submit to **IEEE VR**."

---

### Slide 13 — Conclusion: Your Eyes Are VR’s Smartest Co-Pilot `[6:35 – 7:00]`
"To return to that surgical trainee from minute one: VR shouldn’t force a choice between feeling nauseous or flying blind. By listening to **90 Hz eye telemetry**, smoothly stabilizing only when needed, and warning us **45 seconds early**, we protect both the trainee’s comfort and surgical hands. Thank you to Dr. Adhanom, Dr. Idema, and Texas State—I welcome your questions!"

---

## 3–5 Minute Q&A Defense Cheat Sheet

1. **Q: Doesn’t bright virtual lighting shrink pupils (pupillary light reflex) and fool your Pupil Wobble (PUI) score?**  
   **A:** Great catch! Module 1 reads average scene luminance every frame (`v_t`) and subtracts a calibrated pupillary light-reflex baseline before computing PUI. Even if sudden glare adds residual noise, our weighted RTDI index shifts emphasis to luminance-invariant Gaze Wander (BCEA) and saccade peak speed.

2. **Q: Why test 36 healthy university adults instead of experienced surgical residents right away?**  
   **A:** Our G*Power 3.1 calculation calls for 30 participants for 85% statistical power (`f = 0.25`); recruiting 36 protects against dropouts. Using the standardized FLS peg-transfer drill lets novices reach stable baseline motion in a brief 2-minute practice while safely validating human psychophysics and equivalence bounds before hospital resident trials.

3. **Q: How is your method concretely different from Nie et al.’s (2025) Peripheral Teleportation or Fernandes & Feiner (2016)?**  
   **A:** Fernandes & Feiner (2016) lock tunnel size to optic flow/head movement, and Nie et al. (2025) trigger a fixed 55° cutout strictly when camera speed crosses `0.5 m/s` at `0.85` opacity. Our novelty is replacing blind kinematic switches with continuous **physiological state telemetry (RTDI)** at 90 Hz and smooth C1-continuous sigmoid feathering.

4. **Q: Why did you choose a ±1.0 mm equivalence bound for TOST instead of a regular t-test or ANOVA?**  
   **A:** A standard ANOVA only tests whether two conditions *differ*—failing to find a difference does not statistically prove they are equal! **TOST (Two One-Sided Tests)** flips the null hypothesis so we can formally conclude that Bio-Adaptive’s tool accuracy stays clinically equivalent to Unrestricted Control within ±1.0 mm (Lakens, 2017).

5. **Q: What happens if a participant’s nausea spikes faster than your 45-second warning, or if they get very sick?**  
   **A:** Participant safety comes first under TXST IRB Expedited Review: we check verbal FMS (0–20) every 60 seconds, pause trials immediately at `FMS ≥ 10`, enforce 15-minute rest intervals until `FMS ≤ 1`, and remind participants they can stop at any second without penalty.
