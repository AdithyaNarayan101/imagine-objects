# Imagined Objects

Browser experiments on how many moving objects people can track in their imagination. They follow
Balaban & Ullman (2025), *The capacity limits of moving objects in the imagination*, Nature Communications 16:5899
([doi:10.1038/s41467-025-61021-8](https://doi.org/10.1038/s41467-025-61021-8)).

These are independent re-implementations, not the authors' code.

## Contents

| Path | What it is |
|---|---|
| `index.html` | Landing page introducing the project |
| `tasks/tracking.html` | **Imagined Objects Tracking**: a replication of Exp. 1. Balls move for 0.5 s and freeze; press F / J when each would land. Versions: 1b (two balls, default), 1a (one ball), Exp. 2 (watch to impact). Optional feedback and training. |
| `tasks/impact-judgment.html` | **Imagined Impact Judgment**: a new variant. A flash marks each ball's landing on time, too early or too late; participants judge each flash. It tests whether the serial bottleneck is in imagination itself or in readout. |
| `NOTES.md` | Hypotheses, predictions, analysis plan and caveats for the judgment variant |

Each task is a single self-contained HTML file with no build step and no dependencies.

Options shared by both tasks:
- **Scene:** *with wall bounces* (as in the paper) or *no wall contact*. In the no-wall scene, the wall ball is
  replaced by a "drop" ball with the same heights and landing times that drifts away from the wall. The arcing ball
  drifts inward more slowly (80 instead of 100 px/s), so it stays at least 37 px from the wall.
- **Input:** keyboard (F / J, or 1 / 2 / 3 in the judgment task) or on-screen buttons for phones and tablets. In the
  tracking task, the Left / Right ball buttons sit under the scene in portrait and beside it in landscape. The data
  record which input was used (`key`, `touch` or `click`), since touch timing differs from keyboard timing.

## Running

- **Locally:** open any HTML file in a browser.
- **GitHub Pages:**
  1. Push this folder as a repository.
  2. In **Settings → Pages**, choose *Deploy from a branch*, select `main` and `/ (root)`.
  3. The landing page is then served at `https://<user>.github.io/<repo>/`.

## Data

Data never leaves the participant's browser. Each task downloads CSV files:
- one after every test block;
- a combined `_ALL.csv` at the end;
- a backup copy kept in the browser's localStorage.

There is one row per trial, with ball-level columns prefixed `left_` / `right_`. Key columns:

- **Both:** `scene`; ball `type` is `hyp` (arc), `wall` (bounces off the wall) or `drop` (no-wall scene).
- **Tracking:** `left_true_ms`, `left_rt_ms`, `left_input`, `first_rt_ms`, `second_rt_ms`, `response_gap_ms`, `two_unique_responses`, `feedback`.
- **Impact judgment:** `left_offset_ms`, `left_truth`, `left_response`, `left_correct`, `left_landing_rank`, `left_ask_order`, `left_resp_input`, `n_balls`.

To collect data from remote participants, the files would need to be emailed back, or the tasks connected to a
backend such as a form endpoint or JATOS. That isn't included here.

## Implementation notes

- **Scene:** the geometry, starting heights, speeds and 1.0–1.6 s impact times follow the paper.
- **Physics:**
  - The cannonball ball's parameters imply gravity of 350 px/s² and a ball radius of 20 px, so those are used.
  - The wall ball keeps the paper's heights and horizontal speed. Its initial vertical speed is solved so that it lands at exactly 1.0, 1.2, 1.4 or 1.6 s, because the paper's Pymunk wall-friction settings are not reported.
- **Timing:** event timestamps come from the browser's high-resolution clock. Actual flash and freeze frame times are logged alongside the intended ones.
