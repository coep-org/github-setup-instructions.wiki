To take the presentation and implement it live inside the `https://github.com/coep-org` organization for the **Semiconductor Diode** studio topic, you must follow a structured configuration sequence. This ensures faculty members see an automated, clean, and interactive demonstration environment when you run through your slides.

---

### Step 1: Initialize the Master Template Repository

Before creating mock student records, you must build the "blueprint" repository that faculty would distribute to the entire batch.

1. Navigate to your organization dashboard (`https://github.com/coep-org`) and click **New repository**.
2. Set the name to: `template-studio-semiconductor-diodes`.
3. Under **Visibility**, select **Public** (or Internal if you want to keep it hidden from the outer web).
4. **Crucial Action:** Check the checkbox for **"Template repository"** under the repository name. This allows students/faculty to instantly copy the exact layout.
5. Initialize it with a blank `README.md`.

---

### Step 2: Establish the Directory Layout & Baseline Files

Clone your newly created template repository locally, or use the GitHub web interface to build the following exact directory structure. Populate the folders with baseline content:

#### 1. Create a `Documentation/` folder

Add a file named `Documentation/Statement_of_Work.md`. This defines the studio challenge to the faculty:

```markdown
# Statement of Work (SoW): Automotive Voltage Conditioning Module
## Objective
Design and validate a dual-stage circuit to condition a noisy ±12V automotive sensor input line down to a safe 0V–5V microcontroller range, and implement a stable local 3.3V power rail.

## Acceptable Hardware Boundaries
- Target Overvoltage Protection Limit: 5.1V Max
- Target Forward Voltage Drop ($V_f$) for Clipping: < 0.4V
- Regulator Stability: 3.3V ± 5% under load variations.

```

#### 2. Create a `Simulation_and_Design/` folder

Add an empty placeholder text file named `Simulation_and_Design/circuit_simulation.asc` (simulating an LTSpice file layout).

#### 3. Create an `Engineering_Journal/` folder

Create three files corresponding to the course timeline:

* `Engineering_Journal/phase1_physics_mapping.md`
* `Engineering_Journal/phase2_design_iterations.md`
* `Engineering_Journal/phase3_diagnostic_logs.md`

*(Leave these blank or with short instructional prompts in the template repository, as students will fill them out later).*

---

### Step 3: Implement Automated Faculty Evaluation Rubrics (Issue Templates)

To demonstrate how faculty can track milestones continuously without spreadsheets, configure a GitHub Issue Template inside the template repository.

1. Inside your repository, create a directory path: `.github/ISSUE_TEMPLATE/`.
2. Create a file inside that folder named `studio-evaluation-tracker.md`.
3. Paste the following configuration structure into it:

```markdown
---
name: 'Studio Milestone Progress Tracker'
about: Standard institutional grading and checkpoint rubric for faculty.
title: '[EVALUATION]: Team-XX | Diode Application Studio'
labels: studio-checkpoint, status-in-progress
---

## 📋 Faculty Continuous Assessment Checklist

### 🟦 Phase 1: Semiconductor Physics Foundations (Due Week 4)
- [ ] Team has mathematically justified device selection (e.g., Schottky vs. Standard Si).
- [ ] Energy band diagrams and Fermi level adjustments under forward/reverse bias are documented.
- [ ] Junction Capacitance ($C_j$) effects on high-frequency switching are calculated.

### 🟨 Phase 2: Simulation & Design Review (Due Week 8)
- [ ] SPICE Netlists execute without convergence errors.
- [ ] Clipping and Clamping thresholds meet safe microcontroller thresholds (0V to 5V).
- [ ] Zener dropping resistor values match thermal safe-operating regions ($P_z$).

### 🟩 Phase 3: Hardware Verification & Diagnostics (Due Week 12)
- [ ] Physical prototyping on breadboard/PCB demonstrates clear waves matching simulation.
- [ ] Student team successfully logged at least one explicit failure, identifying the physics root cause.

```

---

### Step 4: Create a Live "Mock Student Team" Repository

To show faculty a working example during the presentation, you need a repository that simulates a team actively halfway through the course.

1. Go back to `coep-org`, click **New repository**.
2. Select **`coep-org/template-studio-semiconductor-diodes`** as the Repository Template.
3. Name this repository: `2026-studio-diode-team04`.
4. Inside this repository, manually populate the fields to mock a high-performing student team:
* **Open a Live Issue:** Click the **Issues** tab, click **New Issue**, and select your *Studio Milestone Progress Tracker*. Title it `[EVALUATION]: Team-04 | Sensor Protection Subsystem`. Manually check off Phase 1 to show a milestone in action.
* **Fill out a Diagnostic Log:** Go to `Engineering_Journal/phase3_diagnostic_logs.md` and commit the **Zener Diode Overheating Bug Log** artifact (from the previous step data) into this repository.



---

### Step 5: Configure the Org-Level Landing Page (Optional but Recommended)

To make your organization look professionally prepped for the presentation:

1. Create a public repository named exactly `.github` under `coep-org`.
2. Inside it, create a `profile/README.md` file.
3. Add a welcoming title and description on this page:
```markdown
# Welcome to COEP Technological University - Electronics Studio Centers
This workspace hosts the active, industry-aligned experiential learning courses for the Electronics Department, adapting the KLE Tech & ApniLeap operational models.

```



This markdown text will automatically display as a clean landing page whenever a faculty member visits `https://github.com/coep-org`.