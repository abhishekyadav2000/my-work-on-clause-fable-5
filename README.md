# My work on Claude Fable 5

Experiments and interactive demos built with Claude Fable 5.

## Contents

### EXOFRAME — Interactive Exoskeleton Demo

- [`exoskeleton-demo.html`](exoskeleton-demo.html) — Standalone interactive simulation you can open in any browser, show to clients, and reuse.

![EXOFRAME interactive exoskeleton demo — without exoskeleton mode](assets/exoskeleton-demo-preview.png)

The Visualizer tool was unavailable, so this was built as a self-contained demo file instead.

**Without exoskeleton** — the person leans on forearm crutches with buckled knees, swaying slightly, unable to bear weight or step.

**With EXOFRAME** — the powered exoskeleton assembles onto the figure and a full walking gait animates: hip actuators swing the legs, knee modules bend and lock, and the 3D-printed shells move with each limb.

For showcasing to clients, it includes:

- **Tappable component chips** (hip actuators, knee modules, printed shells, gait sensors, power pack) — each highlights and explains its role in plain language
- **A customizer**: support level (lower-limb, full-body with spine frame and arm assist, or upper-limb only), printed shell color swatches, user height, and walking pace — the figure updates in real time
- **A live spec card** that recalculates frame weight, print hours, material, and estimated build cost as the configuration changes, ending with a "Request a custom fitting" button to demo your order flow

> **Disclaimer:** Real powered exoskeletons are regulated medical devices — they require clinical assessment, engineering certification, and trained fitting, and the numbers shown are illustrative. This demo is great for communicating the vision and gathering interest, but actual orders for people with paralysis would need to go through proper medical and regulatory channels.

**To run:** Open `exoskeleton-demo.html` in any modern browser.

---

### EXOFRAME — Cinematic Product Showcase

- [`exoframe-showcase.html`](exoframe-showcase.html) — Full cinematic product showcase, structured the way market leaders sell mobility hardware.

![EXOFRAME cinematic product showcase — choose your augmentation](assets/exoframe-showcase-preview.png)

#### Market research grounding

- **Open Bionics' Hero Arm** — six grip modes, breathable 3D-printed design, 50+ magnetic covers; sells self-expression, not just function. Key insight: people with limb differences wanted to celebrate their difference with something fantastical, not hide it with lifelike prosthetics.
- **ReWalk** — motorized hip/knee joints driven by motion sensors responding to upper-body balance shifts, with a backpack computer and battery.
- **EksoNR** — detects patient posture and gait automatically; clinicians tune assistance levels per patient.
- **Cost story** — 3D printing lets Open Bionics sell at roughly a third of traditional bionics cost, with print-and-assembly around 40 hours.

#### What the showcase does

**01 — Body map.** A shaded, anatomical human figure under a studio spotlight with a slow scan-line sweep. Tappable glowing hotspots on the hand, hips, and spine. Four modules: **EXO Hand One** (upper limb), **EXO Gait** (legs), **EXO Core** (trunk/spine), **EXO Total** (full body). Selecting one assembles that hardware onto the body in real time.

**02 — Live demos per module.**
- *Hand One*: articulated bionic hand with metallic segments, knuckle joints, glowing fingertip pads, and a pulsing EMG socket. Tap **Open / Power grip / Precision pinch / Point** and fingers curl into each grip, with a signal pulse traveling from the muscle sensor to the knuckles.
- *Gait / Total*: shaped, shaded walking figure with hip and knee actuators firing through a real gait cycle, adjustable pace. Total mode adds the spine frame and arm-assist struts mid-walk.
- *Core*: seated wheelchair scene — toggle the frame on and watch posture straighten and the arm rise to reach a shelf.

**03 — "Make it yours."** Six named finishes (Ion Teal, Ember, Titanium, Ultraviolet, Hero Gold, Bio Green) that recolor every shell across every scene instantly — the magnetic-cover identity play.

**04 — Build sheet.** Weight, print hours, materials, and cost range update per module, with a fitting-request CTA, plus three market-proof cards (FDA-cleared category, ⅓-cost economics, customization-as-identity).

> **Disclaimer:** Design targets shown are illustrative — clinical fitting and regulatory clearance are required for real deployments. Honest framing builds more trust than hiding it.

**To run:** Open `exoframe-showcase.html` in any modern browser.

---

### Sidi Bou Said 3D Prompt

- [`prompt.md`](prompt.md) — Full prompt for generating a photo-realistic, navigable 3D scene of Sidi Bou Said, Tunisia using Three.js.
