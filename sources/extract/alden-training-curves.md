---
type: source
kind: figures
origin: "Tianyu Yang, Terry Ruas, Yijun Tian, Jan Philip Wahle, Daniel Kurzawe, Bela Gipp; University of Göttingen, University of Notre Dame, State and University Library of Göttingen"
published: 2025-10-29
captured: 2026-12-27
location: "https://arxiv.org/e-print/2510.25668v1, four_panels_comparison.pdf"
version: "source package of v1, sha256 2092e760"
read: panels a to c of figure 3
route: file
---
# ALDEN's figure 3 read as numbers: training with and without the penalty on page tokens

## Notes
**What it is and what it can establish:** Reward of the answer, entropy and drift of the page tokens during training, with and without the authors' "visual semantic anchoring" (VSA). The run without it fell at step 50 of panel a and is not drawn further.

**Where it got its information:** first-hand: a figure of the authors, read by a script of ours from the drawn points.

**Limits:** One run each. The text says that this comparison used batches of 512. Panels b and c run to about step 440, panel a to step 85, so they seem to come from other runs, with smaller batches; the authors do not say. At 512 one pass over the data is 60 steps, by our arithmetic.

**Left out:** Panel d, the drift of the generated tokens, where the two runs end close together.

## Text
Output of our script over the vector figure four_panels_comparison.pdf in the arXiv source package of 2510.25668v1 (figure 3 of both versions of the paper). "raw" is the thin line, "smooth" the thick one. After the bar: training step and value of the curve at that step. Values are read from the drawn points and scaled by the grid lines.
Panel a: "the turn-level reward of the answer action"; panel b: "token-level entropy"; panel c: "the KL divergence of visual tokens".

panel a
with VSA raw | last step 85 last 0.483 max 0.548 | 0:0.165 10:0.194 20:0.251 30:0.442 40:0.425 50:0.540 60:0.455 70:0.515 80:0.548 | steps 44 to 50: 0.48 0.43 0.45 0.42 0.45 0.48 0.54
with VSA smooth | last step 85 last 0.486 max 0.512 | 0:0.165 10:0.173 20:0.249 30:0.375 40:0.439 50:0.466 60:0.476 70:0.489 80:0.512 | steps 44 to 50: 0.44 0.44 0.44 0.44 0.44 0.45 0.47
without VSA raw | last step 50 last 0.041 max 0.392 | 0:0.202 10:0.211 20:0.263 30:0.179 40:0.338 50:0.041 | steps 44 to 50: 0.34 0.35 0.37 0.36 0.35 0.27 0.04
without VSA smooth | last step 50 last 0.271 max 0.343 | 0:0.202 10:0.180 20:0.253 30:0.192 40:0.285 50:0.271 | steps 44 to 50: 0.32 0.33 0.34 0.34 0.34 0.33 0.27
panel b
with VSA raw | last step 439 last 0.369 max 0.738 | 0:0.669 50:0.476 100:0.416 150:0.389 200:0.294 250:0.301 300:0.289 350:0.362 400:0.322 
with VSA smooth | last step 439 last 0.367 max 0.709 | 0:0.669 50:0.485 100:0.432 150:0.382 200:0.291 250:0.321 300:0.274 350:0.347 400:0.359 
without VSA raw | last step 437 last 0.166 max 0.696 | 0:0.696 50:0.310 100:0.207 150:0.182 200:0.281 250:0.334 300:0.430 350:0.253 400:0.180 
without VSA smooth | last step 437 last 0.153 max 0.696 | 0:0.696 50:0.330 100:0.188 150:0.181 200:0.273 250:0.345 300:0.464 350:0.280 400:0.164 
panel c
with VSA raw | last step 439 last 0.593 max 0.887 | 0:0.674 50:0.734 100:0.433 150:0.584 200:0.691 250:0.816 300:0.574 350:0.740 400:0.728 
with VSA smooth | last step 439 last 0.624 max 0.698 | 0:0.674 50:0.659 100:0.569 150:0.642 200:0.654 250:0.647 300:0.624 350:0.621 400:0.610 
without VSA raw | last step 437 last 2.454 max 2.983 | 0:0.724 50:1.203 100:1.899 150:2.454 200:1.969 250:1.936 300:1.802 350:2.506 400:2.256 
without VSA smooth | last step 437 last 2.613 max 2.670 | 0:0.724 50:1.254 100:1.919 150:2.033 200:1.842 250:1.841 300:2.053 350:2.478 400:2.303 
