# My work on Claude Fable 5

Experiments and interactive demos built with Claude Fable 5.

## Contents

### EXOFRAME — Interactive Exoskeleton Demo

- [`exoskeleton-demo.html`](exoskeleton-demo.html) — Standalone interactive simulation you can open in any browser, show to clients, and reuse.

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

### Sidi Bou Said 3D Prompt

- [`prompt.md`](prompt.md) — Full prompt for generating a photo-realistic, navigable 3D scene of Sidi Bou Said, Tunisia using Three.js.
