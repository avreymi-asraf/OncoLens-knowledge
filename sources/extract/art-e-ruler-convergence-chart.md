---
type: source
kind: other
origin: "OpenPipe"
published: 2025-07-11
captured: 2026-12-24
location: "https://openpipe.ai/blog-images/ruler/convergence_speed.webp"
read: full
route: file
---
# The convergence chart of the RULER post, read as numbers

## Notes
**What it is and what it can establish:** Validation accuracy by training step for two runs of ART-E, the hand-written reward ("Manual RL") and RULER. The hand-written curve matches, point for point up to step 505, the published ART-E run in [[sources/art-e-blog-charts]], and goes on to about step 750, which the earlier post does not show.

**Where it got its information:** first-hand: a chart OpenPipe published. A script of ours measured the coloured lines in the picture; the text below is its output.

**Limits:** Read from pixels of a picture of 702 by 548: an error of about 0.005 in accuracy, and values at multiples of 30 steps are interpolated along the line. Each evaluation is on 100 questions.

**Left out:** nothing.

## Text
axis calibration: step 0 at x=80, step 600 at x=552; 0.9 at y=146, 0.8 at y=212
RULER [(0, 0.449), (30, 0.92), (60, 0.923), (90, 0.931), (120, 0.922), (150, 0.931), (180, 0.929), (210, 0.902), (240, 0.923), (270, 0.949), (300, 0.903), (330, 0.932), (360, 0.942), (390, 0.943)]
RULER right-most pixel of the line at step 394.06779661016947
Manual RL [(0, 0.412), (30, 0.651), (60, 0.653), (90, 0.732), (120, 0.799), (150, 0.744), (180, 0.841), (210, 0.823), (240, 0.872), (270, 0.931), (300, 0.941), (330, 0.911), (360, 0.883), (390, 0.939), (420, 0.903), (450, 0.951), (480, 0.944), (510, 0.96), (540, 0.952), (570, 0.948), (600, 0.951), (630, 0.937), (660, 0.902), (690, 0.911), (720, 0.931), (750, 0.932)]
Manual RL right-most pixel of the line at step 751.271186440678
