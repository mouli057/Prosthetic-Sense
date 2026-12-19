# ProstheticSense

ProstheticSense is a simple concept for monitoring the fit of a child's prosthetic socket at home.

When a prosthetic socket does not fit well, it can cause pain, skin problems, and changes in walking. Clinics usually check the fit only during appointments, which may be several months apart. ProstheticSense aims to help identify fit problems sooner.

## What it does

ProstheticSense combines two types of information:

- **Socket pressure:** Sensors inside the socket measure pressure in different areas.
- **Walking motion:** A smartphone camera measures how the child walks.

The system compares the new measurements with earlier sessions. This can help show whether pressure or walking patterns are changing.

## Interactive demo

Open `prostheticsense_interactive_demo.html` in a web browser to try a simulated demonstration.

The demo includes:

1. Socket pressure readings across eight areas
2. Walking changes over time
3. A clinician review routing example
4. The six main system parts
5. A socket replacement forecast

All data in the demo is simulated. It is only a demonstration and does not provide medical advice.

## Main system parts

| Part | Simple meaning |
|---|---|
| FDSSA | Sensors that measure pressure inside the socket |
| KGDIE | A camera tool that measures walking |
| AFFLE | Combines pressure and walking information |
| CLSRA | Sends higher-risk findings to a clinician |
| FGTFE | Helps estimate when a new socket may be needed |
| CMNM | Uses a camera for mirror-based phantom limb pain coping |
| ELCR | Keeps the child's fit, walking, growth, and pain records together |

## How to view it locally

From this repository folder, run:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173/prostheticsense_interactive_demo.html`.

## Safety

ProstheticSense is a research and demonstration concept. It is not a medical diagnosis or treatment tool. A clinician should review concerning symptoms and decide on care.
