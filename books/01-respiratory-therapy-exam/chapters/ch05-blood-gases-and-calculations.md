# Chapter 5: Evaluating Results, Part 1: Blood Gases, CO-Oximetry and Cardiopulmonary Calculations

> **DRAFT: needs RRT clinical review before publication.**

## What this chapter covers on the exam

Blood gas interpretation sits at the center of the *Evaluate Procedure Results* section (7 scored items in the Breadth of Knowledge portion). It also drives many of the 40 decision-making items in the Depth of Clinical Judgment portion. If you can read a blood gas quickly and know what to do next, you'll pick up points across the whole exam.

After this chapter you should be able to:

- interpret any arterial blood gas (ABG) in six steps
- tell an acute problem from a chronic one, and a single disorder from a mixed one
- spot a bad sample before it leads to a bad decision
- use CO-oximetry when pulse oximetry can't be trusted
- calculate and use the A–a gradient, P/F ratio, oxygenation index, VD/VT and oxygen content
- turn a blood gas into the right ventilator or oxygen change

---

## 5.1 Normal values

Memorize this table. The exam assumes you know these values without being told.

| Value | Normal (adult, arterial) | Notes |
|---|---|---|
| pH | 7.35–7.45 | < 7.35 = acidemia; > 7.45 = alkalemia |
| PaCO2 | 35–45 mm Hg | The respiratory component |
| HCO3⁻ | 22–26 mEq/L | The metabolic component |
| Base excess | −2 to +2 mEq/L | Negative = metabolic acid gain or base loss |
| PaO2 | 80–100 mm Hg | Room air, sea level, young adult; falls with age |
| SaO2 | 95–100% | |
| CaO2 | about 20 mL O2/dL | Oxygen content |
| Mixed venous PvO2 | about 40 mm Hg | |
| Mixed venous SvO2 | about 75% (normal range roughly 65–80%) | Falls when delivery can't meet demand |

---

## 5.2 Six steps to interpret any blood gas

Work through these steps in order every time, even when the answer looks obvious. Exam writers build distractors around the steps people skip.

**Step 1: Does the sample make sense?**
Check that it fits the patient (for example, a PaO2 of 140 mm Hg in a patient breathing room air with an SpO2 of 88% is not believable). If you have time, check internal consistency with the Henderson equation:

> [H⁺] (nEq/L) = 24 × PaCO2 ÷ HCO3⁻

| pH | 7.20 | 7.30 | 7.40 | 7.50 | 7.60 |
|---|---|---|---|---|---|
| [H⁺] nEq/L | 63 | 50 | 40 | 32 | 25 |

If the calculated [H⁺] is far from the reported pH, suspect a transcription or analyzer error.

**Step 2: Look at the pH.** Below 7.35 is acidemia; above 7.45 is alkalemia; 7.35–7.45 is normal (or fully compensated).

**Step 3: Find the primary problem.**
- **Respiratory**: PaCO2 moves in the *opposite* direction to pH (PaCO2 up, pH down; PaCO2 down, pH up).
- **Metabolic**: HCO3⁻ moves in the *same* direction as pH (HCO3⁻ down, pH down; HCO3⁻ up, pH up).

**Step 4: Judge compensation.**
- **Uncompensated (acute):** pH abnormal; only the primary value is abnormal.
- **Partially compensated:** pH still abnormal; the other value has started moving to offset the primary problem.
- **Fully compensated:** pH back within 7.35–7.45; both PaCO2 and HCO3⁻ abnormal. The body doesn't overcompensate, so the side of 7.40 the pH sits on usually tells you the primary problem.

To catch **mixed disorders**, compare the actual compensation to the expected compensation (Section 5.3).

**Step 5: Assess oxygenation.**
On room air at sea level, classify hypoxemia as:

| Severity | PaO2 (room air) |
|---|---|
| Mild | 60–79 mm Hg |
| Moderate | 40–59 mm Hg |
| Severe | < 40 mm Hg |

For a patient on oxygen, a quick rule of thumb for healthy lungs is **expected PaO2 ≈ FiO2 (%) × 5**. On 40% oxygen you would expect about 200 mm Hg. A much lower value points to a gas exchange problem; Section 5.6 shows how to measure it.

**Step 6: Put it in context and decide.**
The exam rarely asks you to *just* label a gas. It asks what you'd do next. Always connect the numbers to the patient in front of you.

---

## 5.3 Expected compensation

| Primary disorder | Expected compensation | Rule of thumb for pH |
|---|---|---|
| Acute respiratory acidosis | HCO3⁻ rises about **1** mEq/L per 10 mm Hg rise in PaCO2 | pH falls about 0.08 per 10 mm Hg |
| Chronic respiratory acidosis | HCO3⁻ rises about **3.5** mEq/L per 10 mm Hg rise in PaCO2 | pH falls about 0.03 per 10 mm Hg |
| Acute respiratory alkalosis | HCO3⁻ falls about **2** mEq/L per 10 mm Hg fall in PaCO2 | pH rises about 0.08 per 10 mm Hg |
| Chronic respiratory alkalosis | HCO3⁻ falls about **4–5** mEq/L per 10 mm Hg fall in PaCO2 | |
| Metabolic acidosis | **Winter's formula:** expected PaCO2 = (1.5 × HCO3⁻) + 8 ± 2 | |
| Metabolic alkalosis | PaCO2 rises about **0.7** mm Hg per 1 mEq/L rise in HCO3⁻ (± 2) | Compensation is limited; PaCO2 rarely climbs above about 55 |

**How to use it:** if the measured value falls outside the expected range, a second disorder is present. For example, in metabolic acidosis, a PaCO2 *higher* than Winter's range means the patient is also failing to ventilate. That's a concurrent respiratory acidosis and a warning sign of fatigue.

### Worked examples

| # | Patient | pH | PaCO2 | HCO3⁻ | Interpretation |
|---|---|---|---|---|---|
| A | Anxious adult with chest pain | 7.52 | 29 | 23 | **Acute respiratory alkalosis.** Expected acute HCO3⁻ ≈ 22; 23 fits. |
| B | Adult with severe diarrhea | 7.29 | 30 | 14 | **Metabolic acidosis, appropriately compensated (partially).** Winter's: 1.5 × 14 + 8 = 29 ± 2 → 27–31; 30 fits. |
| C | Adult just after cardiac arrest | 7.10 | 50 | 15 | **Combined respiratory and metabolic acidosis.** Winter's predicts about 30; a PaCO2 of 50 means ventilation is also inadequate. |
| D | Stable COPD clinic patient | 7.35 | 62 | 33 | **Chronic (compensated) respiratory acidosis.** Expected chronic HCO3⁻ ≈ 24 + 3.5 × 2.2 ≈ 32; 33 fits. |
| E | Same patient with a chest infection | 7.25 | 80 | 34 | **Acute-on-chronic respiratory acidosis.** The kidneys had already raised HCO3⁻, but the new rise in PaCO2 has outrun compensation. |

---

## 5.4 Bad samples: recognize them before you act

| Problem | What happens to the numbers | How to recognize it | Fix |
|---|---|---|---|
| **Air bubble** in the syringe | PaO2 drifts toward about 150 mm Hg (room-air PO2); PaCO2 falls | PaO2 too high for the patient's FiO2 or SpO2 | Expel bubbles immediately; repeat the sample |
| **Venous sample** | PaO2 low (often < 40–50), PaCO2 a little high, SaO2 low | Results don't match a normal SpO2; no pulsatile flashback | Repeat the arterial sample |
| **Delayed analysis** at room temperature | PaO2 falls, PaCO2 rises, pH falls (white cells keep using O2) | Long delay before the analyzer | Analyze promptly; follow your analyzer's time limits |
| **Too much liquid heparin** | Dilution lowers PaCO2 and HCO3⁻ | Small sample volume in a liquid-heparin syringe | Use dry (lyophilized) heparin syringes and adequate volume |

**Before a radial puncture**, confirm collateral circulation (modified Allen test, where your facility uses it). After the puncture, hold pressure for at least 3–5 minutes, longer if the patient is anticoagulated. When drawing from an arterial line, discard enough blood to clear the line's dead space first.

**Quality control:** blood gas analyzers need regular calibration and controls run at the levels your facility's QC policy requires. Never report results from an analyzer that has failed QC (this links to the Quality Control topic in Chapter 9).

---

## 5.5 CO-oximetry: when SpO2 lies

A standard two-wavelength pulse oximeter can't tell oxyhemoglobin from some abnormal hemoglobins. A **CO-oximeter** measures multiple wavelengths and reports oxyhemoglobin (O2Hb), carboxyhemoglobin (COHb), methemoglobin (MetHb) and total hemoglobin.

### Carbon monoxide (CO) poisoning
- **Clues:** fire or smoke exposure, faulty heater or generator, several people in one home with headache, nausea or confusion.
- **The trap:** the pulse oximeter counts COHb as oxyhemoglobin, so **SpO2 can read near-normal while the patient is severely hypoxic at the tissue level.** The PaO2 can also be normal.
- **Normal COHb:** under about 3% in non-smokers; smokers can run up to about 10%.
- **Test:** arterial (or venous) blood with CO-oximetry. Pulse CO-oximeters (SpCO) are useful for screening, but confirm with blood.
- **Treatment:** 100% oxygen right away (nonrebreathing mask or via an artificial airway). Oxygen shortens the half-life of COHb from roughly 4–6 hours on room air to roughly 1–1½ hours. Hyperbaric oxygen shortens it further and is considered for severe cases (for example, loss of consciousness, neurologic deficits or pregnancy).

### Methemoglobinemia
- **Causes:** topical anesthetics such as benzocaine, dapsone, nitrates and some other drugs; rare inherited forms.
- **Clues:** cyanosis and an **SpO2 that sits around 85% and won't improve with more oxygen**, while the PaO2 is normal or high. The blood may look chocolate-brown.
- **Test:** CO-oximetry (MetHb level).
- **Treatment:** stop the cause; methylene blue for significant levels (avoid it in G6PD deficiency).

---

## 5.6 Cardiopulmonary calculations

### Alveolar air equation and A–a gradient

> PAO2 = FiO2 × (PB − 47) − (PaCO2 ÷ 0.8)
> P(A–a)O2 = PAO2 − PaO2

At sea level (PB = 760 mm Hg) on room air with a normal PaCO2 of 40:
PAO2 = 0.21 × 713 − 50 ≈ **100 mm Hg**.

A normal A–a gradient on room air is about **5–15 mm Hg** in young adults. It widens with age (a rough estimate is age ÷ 4 + 4) and on high FiO2.

### Use the gradient to find the cause of hypoxemia

| Cause | A–a gradient | Response to more O2 | Example |
|---|---|---|---|
| Low inspired O2 | Normal | Good | High altitude |
| Hypoventilation | Normal | Good, but fix the ventilation | Opioid or sedative overdose |
| V/Q mismatch | Increased | Good | COPD, asthma, pneumonia |
| Shunt | Increased | **Poor**: PaO2 barely rises as FiO2 goes up | ARDS, atelectasis, consolidation |
| Diffusion defect | Increased | Good | Interstitial lung disease |

**Exam pattern:** hypoxemia that barely improves when the FiO2 is increased (refractory hypoxemia) means shunt. The answer is usually to add or increase **PEEP/CPAP** to open collapsed alveoli, not more oxygen alone.

### P/F ratio

> P/F = PaO2 ÷ FiO2 (as a decimal)

Normal is roughly 400–500. Under the Berlin definition of ARDS (with PEEP or CPAP of at least 5 cm H2O, bilateral opacities and no full explanation from heart failure or fluid overload):

| ARDS severity | P/F |
|---|---|
| Mild | 201–300 |
| Moderate | 101–200 |
| Severe | ≤ 100 |

The newer **global definition of ARDS** also accepts an **SpO2/FiO2 ratio ≤ 315** (when SpO2 is ≤ 97%) in place of P/F. It also allows patients on high-flow nasal oxygen at 30 L/min or more to qualify. This is useful when no arterial sample is available.

### Oxygenation index (OI)

> OI = (mean airway pressure × FiO2 × 100) ÷ PaO2

OI is used mainly in neonates and children because it accounts for how much pressure it takes to achieve the PaO2. Higher is worse.
- **Neonates (term or near-term, hypoxemic respiratory failure):** OI above about 25 is a common threshold to consider inhaled nitric oxide; OI of 40 or more suggests evaluating for ECMO.
- **Pediatric ARDS:** an OI of 16 or more indicates severe disease.

### Dead space (VD/VT)

> VD/VT = (PaCO2 − P̄ECO2) ÷ PaCO2   (P̄ECO2 = mixed exhaled CO2)

Normal is about 0.2–0.4. A value above about 0.6 suggests the patient will struggle to breathe without ventilator support. Dead space rises with pulmonary embolism, low cardiac output and overdistension.

### Oxygen content and delivery

> CaO2 = (1.34 × Hb × SaO2) + (0.003 × PaO2)
> DO2 = CaO2 × cardiac output × 10

Normal CaO2 is about 20 mL/dL and normal DO2 about 1,000 mL/min. **Almost all oxygen is carried on hemoglobin**, so an anemic patient can have a perfect PaO2 and SaO2 and still have dangerously low oxygen content. Raising the FiO2 helps very little; the patient needs hemoglobin.

---

## 5.7 From blood gas to action

The Depth of Clinical Judgment portion is mostly about what you **add, change, continue or stop**. These patterns cover most blood gas decisions for a patient on a ventilator.

| Finding | Usual action | Watch out for |
|---|---|---|
| High PaCO2 with acidemia (volume control) | Increase the **rate**, or increase VT if it's below about 8 mL/kg predicted body weight and plateau pressure is under 30 cm H2O | Auto-PEEP if the rate goes too high; check expiratory time |
| Low PaCO2 with alkalemia | Decrease the rate (or VT) | If the patient is triggering breaths above the set rate, lowering the set rate won't help; look for pain, anxiety, hypoxemia or fever |
| Low PaO2, FiO2 ≤ 0.60 | Increase **FiO2** | |
| Low PaO2, FiO2 > 0.60 | Increase **PEEP** | Blood pressure and plateau pressure |
| High PaO2 | Decrease **FiO2** first (toward 0.40–0.60), then reduce PEEP in small steps | Don't drop PEEP first in a patient who needed it to stay open |
| Chronic CO2 retainer (COPD) | Aim for the patient's **baseline** pH and PaCO2, not "normal" 40; target SpO2 about 88–92% | Over-ventilating causes alkalemia and loss of compensatory HCO3⁻, which makes weaning harder |
| Metabolic acidosis on a ventilator | Leave the high minute ventilation in place; it's compensation. Treat the cause | Cutting the rate to "fix" a low PaCO2 drops the pH further |

### Changing the rate to reach a target PaCO2

With the same tidal volume, PaCO2 is inversely proportional to alveolar ventilation, so:

> New rate = (current rate × current PaCO2) ÷ desired PaCO2

Example: rate 12, PaCO2 55, desired 40 → 12 × 55 ÷ 40 = 16.5, so set about **16–17 breaths/min**.

---

## Key points

- Use the six steps on every gas: validity → pH → primary problem → compensation → oxygenation → action.
- PaCO2 opposite to pH = respiratory; HCO3⁻ same direction as pH = metabolic.
- Measured compensation outside the expected range means a mixed disorder.
- A PaO2 too high for the FiO2 means an air bubble; repeat the sample.
- In smoke or CO exposure, ignore a normal SpO2. Order CO-oximetry and give 100% O2.
- SpO2 stuck near 85% despite oxygen, with a normal PaO2, points to methemoglobinemia.
- A normal A–a gradient with hypoxemia = hypoventilation or low inspired O2. An increased gradient = lung problem. Poor response to O2 = shunt → PEEP.
- P/F 201–300 / 101–200 / ≤100 = mild / moderate / severe ARDS.
- Low PaO2: FiO2 first up to 0.60, then PEEP. High PaO2: FiO2 down first, then PEEP.

---

## Practice questions

**1.** A 34-year-old man is brought to the emergency department after an overdose of a sedative. Breathing room air, his ABG shows pH 7.27, PaCO2 58 mm Hg, HCO3⁻ 26 mEq/L and PaO2 62 mm Hg. Which interpretation is correct?
A. Acute respiratory acidosis with mild hypoxemia
B. Compensated respiratory acidosis with moderate hypoxemia
C. Metabolic acidosis with mild hypoxemia
D. Combined respiratory and metabolic acidosis

**2.** A patient in diabetic ketoacidosis has pH 7.24, PaCO2 24 mm Hg and HCO3⁻ 10 mEq/L. Which statement best describes this result?
A. Metabolic acidosis with appropriate respiratory compensation
B. Metabolic acidosis with a concurrent respiratory acidosis
C. Metabolic acidosis with a concurrent respiratory alkalosis
D. Fully compensated metabolic acidosis

**3.** A patient with pneumonia has an SpO2 of 91% on room air. The ABG reports pH 7.56, PaCO2 22 mm Hg, HCO3⁻ 19 mEq/L and PaO2 148 mm Hg. What should the therapist do?
A. Report the results and recommend discontinuing oxygen monitoring
B. Repeat the arterial sample, expelling any air bubbles immediately
C. Replace the pulse oximeter probe and recheck the SpO2
D. Recommend a sedative to treat the respiratory alkalosis

**4.** An arterial sample sat at room temperature for 60 minutes before analysis. Compared with the true values, the results will most likely show:
A. higher PaO2, lower PaCO2, higher pH
B. lower PaO2, higher PaCO2, lower pH
C. lower PaO2, lower PaCO2, higher pH
D. no meaningful change for at least 2 hours

**5.** A woman rescued from a house fire is confused and has a headache. Her SpO2 is 99% on a nonrebreathing mask. What should the therapist recommend first?
A. Reduce the FiO2, since the SpO2 is 99%
B. An arterial blood gas with CO-oximetry
C. A chest radiograph
D. Continuous capnography

**6.** After a benzocaine throat spray for a procedure, a patient becomes cyanotic. SpO2 stays at 85% after the FiO2 is raised to 0.50, and the PaO2 is 210 mm Hg. Which is most likely, and what should be measured?
A. Carbon monoxide poisoning; carboxyhemoglobin
B. Methemoglobinemia; methemoglobin by CO-oximetry
C. Intracardiac right-to-left shunt; echocardiogram bubble study
D. Pulse oximeter malfunction; replace the probe

**7.** A ventilated patient with bilateral infiltrates not explained by heart failure has a PaO2 of 90 mm Hg on FiO2 0.60 and PEEP 10 cm H2O. How should this be classified?
A. Mild ARDS
B. Moderate ARDS
C. Severe ARDS
D. Does not meet ARDS criteria

**8.** A 30-year-old at sea level breathing room air has PaCO2 40 mm Hg and PaO2 65 mm Hg. What is the most likely cause of the hypoxemia?
A. Hypoventilation
B. Low inspired oxygen
C. Ventilation/perfusion mismatch
D. A normal finding for the patient's age

**9.** A patient on volume control has VT 450 mL, rate 12/min, pH 7.31, PaCO2 55 mm Hg and HCO3⁻ 27 mEq/L. The physician wants a PaCO2 of 40 mm Hg. Which rate should the therapist set?
A. 9/min
B. 14/min
C. 16/min
D. 20/min

**10.** A patient with severe COPD on a 2 L/min nasal cannula is alert and comfortable. ABG: pH 7.35, PaCO2 62 mm Hg, HCO3⁻ 33 mEq/L, PaO2 58 mm Hg, SpO2 89%. What should the therapist recommend?
A. Increase the cannula to 6 L/min to bring the PaO2 above 80 mm Hg
B. Continue the current therapy
C. Start noninvasive ventilation
D. Intubate and begin mechanical ventilation

**11.** The next day, the same patient is drowsy but arousable and protecting the airway. ABG: pH 7.25, PaCO2 80 mm Hg, HCO3⁻ 34 mEq/L. What should the therapist recommend?
A. Continue the 2 L/min nasal cannula
B. Noninvasive positive pressure ventilation
C. Increase the cannula to 6 L/min
D. Intravenous sodium bicarbonate

**12.** Lab results show Na⁺ 138, Cl⁻ 98 and HCO3⁻ 12 mEq/L with a low pH. Which condition is most consistent with these results?
A. Severe diarrhea
B. Diabetic ketoacidosis
C. Large-volume normal saline infusion
D. Repeated vomiting

**13.** A patient has Hb 8 g/dL, SaO2 99% and PaO2 98 mm Hg. Which statement is correct?
A. Oxygen content is normal because PaO2 and SaO2 are normal
B. Oxygen content is about 11 mL/dL, and raising the FiO2 will add little
C. Oxygen content is about 20 mL/dL
D. The pulse oximeter reading is falsely high because of the anemia

**14.** After two days of repeated vomiting, a patient's ABG shows pH 7.50, PaCO2 47 mm Hg and HCO3⁻ 36 mEq/L. Which interpretation is correct?
A. Partially compensated metabolic alkalosis
B. Uncompensated respiratory acidosis
C. Fully compensated metabolic alkalosis
D. Combined metabolic and respiratory alkalosis

**15.** A patient with ARDS on FiO2 0.70 and PEEP 12 cm H2O now has PaO2 160 mm Hg and SpO2 100%. What is the most appropriate change?
A. Decrease PEEP to 8 cm H2O
B. Decrease FiO2 to 0.50
C. Decrease both FiO2 and PEEP
D. Make no change

---

## Answers and rationales

**1. A.** pH is low and PaCO2 is high, so the problem is respiratory. HCO3⁻ (26) has barely moved, which fits an acute (uncompensated) process. A PaO2 of 62 on room air is mild hypoxemia. The A–a gradient is at or near normal (PAO2 ≈ 150 − 58/0.8 ≈ 77; 77 − 62 = 15), which tells you the hypoxemia comes mainly from hypoventilation. *B* is wrong because there's no meaningful compensation and 62 is mild, not moderate. *C* and *D* are wrong because the HCO3⁻ is normal.

**2. A.** Winter's formula: 1.5 × 10 + 8 = 23 ± 2, so the expected range is 21–25. The measured PaCO2 of 24 is inside the range: appropriate compensation. *B* would need PaCO2 above 25 and *C* below 21. *D* is wrong because the pH is still well below 7.35.

**3. B.** On room air at sea level, a PaO2 of 148 is impossible with an SpO2 of 91%. Even with a PaCO2 of 22, the alveolar PO2 is only about 122. A PaO2 near 150 with a low PaCO2 is the signature of an air bubble. Repeat the sample before making any decisions. *A* and *D* act on invalid data. *C* doesn't explain an impossible PaO2.

**4. B.** White blood cells keep consuming oxygen and producing CO2 in the syringe, so PaO2 falls, PaCO2 rises and pH falls. That's why samples must be analyzed promptly.

**5. B.** In smoke exposure, a pulse oximeter reads carboxyhemoglobin as oxyhemoglobin, so an SpO2 of 99% is meaningless. CO-oximetry measures COHb directly. Keep the patient on 100% oxygen. *A* could be dangerous.

**6. B.** Benzocaine can cause methemoglobinemia. The classic picture is an SpO2 stuck near 85% that doesn't respond to oxygen, despite a high PaO2. CO-oximetry confirms the MetHb level, and methylene blue treats significant levels. *A* fits a fire, not benzocaine. *C*: a shunt would lower the PaO2, but here it's 210. *D* ignores a clear clinical cause.

**7. B.** P/F = 90 ÷ 0.60 = 150, which falls in the 101–200 range: moderate ARDS.

**8. C.** PAO2 ≈ 0.21 × 713 − 40/0.8 ≈ 100. The A–a gradient is 100 − 65 = 35 mm Hg, well above the expected 5–15 for a 30-year-old. An increased gradient means a lung problem such as V/Q mismatch. *A*: hypoventilation would show a high PaCO2 and a normal gradient. *B*: low inspired O2 also keeps the gradient normal. *D*: 35 is not normal at 30.

**9. C.** New rate = 12 × 55 ÷ 40 = 16.5. The closest choice is 16/min. *A* would raise the PaCO2. *D* would likely overshoot and risk auto-PEEP.

**10. B.** This is a chronic, compensated respiratory acidosis in a patient who is comfortable, with an SpO2 in the 88–92% target range for COPD with CO2 retention. Continuing current therapy is correct. *A*: high-flow oxygen aimed at a "normal" PaO2 can worsen hypercapnia. *C* and *D* aren't indicated with a compensated pH and a comfortable patient.

**11. B.** The pH has dropped to 7.25 with a PaCO2 of 80: acute-on-chronic hypercapnic respiratory failure. NIV is first-line when the patient can protect the airway and has no contraindications. *A* ignores the deterioration. *C* risks more CO2 retention. *D* doesn't treat the ventilatory failure.

**12. B.** Anion gap = 138 − (98 + 12) = 28, well above normal (about 8–12). A high anion gap metabolic acidosis fits ketoacidosis. *A* and *C* cause normal-gap (hyperchloremic) acidosis. *D* causes metabolic alkalosis.

**13. B.** CaO2 = (1.34 × 8 × 0.99) + (0.003 × 98) ≈ 10.6 + 0.3 ≈ 10.9 mL/dL, about half of normal. The hemoglobin is already nearly fully saturated, so more FiO2 adds only dissolved oxygen, which is tiny. *A* confuses saturation and pressure with content. *D*: anemia doesn't cause a falsely high SpO2.

**14. A.** pH and HCO3⁻ are both up: metabolic alkalosis. Expected PaCO2 = 40 + 0.7 × (36 − 24) ≈ 48 ± 2, so 46–50. The measured 47 shows appropriate respiratory compensation, but the pH is still above 7.45, so it's partially compensated. *C* would need a normal pH. *B* and *D* misread the primary problem.

**15. B.** The patient is over-oxygenated. Reduce FiO2 first to limit oxygen exposure, then lower PEEP in small steps if oxygenation stays adequate. *A* and *C*: dropping PEEP first risks alveolar collapse in ARDS. *D* leaves the patient on an unnecessarily high FiO2.
