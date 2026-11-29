# Imagined Impact Judgment — study notes

Follow-up to Balaban & Ullman (2025), *The capacity limits of moving objects in the imagination*, Nature Communications 16:5899.

## Question

The paper's Experiment 1b shows that when people continue the motion of two objects in imagination and **press a key when each lands**, the second press comes several hundred ms late. That matches a model that simulates one object at a time. Experiment 2 (watching the balls land) removes most of the delay, so the paper argues the limit is not simple motor execution.

Experiment 1b still requires timing an action to each object, though. So where does the bottleneck sit?

- **H1: serial imagination.** Only one object can be moved forward in imagination at a time. The second object's simulation starts only after the first one is finished.
- **H2: parallel imagination, serial readout.** Both objects are moved forward in parallel, but turning that imagined state into a timed action (or into conscious access / a decision) happens one object at a time.

## Design

`tasks/impact-judgment.html` uses the same scenes as Exp 1/1b:
- **Balls:** one cannonball and one wall ball.
- **Impact times:** 1.0, 1.2, 1.4 or 1.6 s.
- **Motion:** freezes after 0.5 s.

The change from 1b:
- Participants **do not press at impact**. Instead, a flash appears at each ball's landing spot at the true impact time plus an offset.
- With the default offsets of −300, 0 and +300 ms, a third of flashes are on time, a third early and a third late. Offsets are balanced separately for each ball slot.
- After the flashes, the participant judges each ball's flash as **too early / on time / too late** (keys 1, 2, 3). With two balls, the two judgments are asked in random order.
- **One-ball and two-ball trials are mixed.** Default: 32 one-ball and 64 two-ball trials, giving 160 judgments. They can also be run in separate blocks.
- **Perception control:** the animation plays to impact. This is the analogue of Exp 2 and gives a baseline for judging flashes with no imagination.

No timed motor response is tied to the imagined impact. Both flashes play out before any response is given. So if a serial delay remains, it is in the imagined motion itself.

## Predictions

Let *s* be the extra delay of a serially simulated second object; the paper's response gaps suggest *s* is roughly 300–700 ms.

| | One ball | Two balls |
|---|---|---|
| **H1** (serial imagination) | Accurate | For one ball per trial the imagined landing comes late. Its on-time flashes are judged **"too early"**, its late flashes (+300) tend to be judged **"on time"**, and the "late" responses shift to the right. Pooled over trials, the second object's effective impact time is **longer** and judgments are less accurate than with one ball. |
| **H2** (parallel imagination, serial readout) | Accurate | Judgments for **both** balls are about as good as with one ball: no early bias for on-time flashes and a similar accuracy. If anything, the second-asked judgment is a little noisier (memory), with no shift in timing. |

## Analysis plan

1. **Main test:** proportion "too early" for **on-time** flashes, two-ball vs one-ball. H1 predicts more "too early" in two-ball trials; H2 predicts no difference.
2. **Psychometric fit.** For each condition, fit the cumulative probability of "late" or "on time or late" against flash offset. Compare the point of subjective simultaneity and the slope between one-ball and two-ball trials.
   - H1: the two-ball curve shifts right and/or flattens. Under H1 it is a *mixture* of an accurate curve and a curve shifted by *s*.
   - H2: same curves.
3. **Subjective impact time** (the counterpart of the tracking task's response-time plot, shown on the end screen).
   - **Model:** the imagined landing time is Normal(*T* + *d*, σ). A flash at offset *o* is judged "on time" if
     |*o* − (imagined − *T*)| ≤ *c*, otherwise "too early" or "too late".
   - **Fit:** *d* is fitted by maximum likelihood for each condition (one ball; two balls, lands first; two balls,
     lands second) and each true impact time, with σ and *c* shared.
   - **Plot:** estimated subjective impact time, *T* + *d*, against *T*, with a dashed line for perfect timing.
   - **Predictions:** H1 puts one two-ball series above the line, roughly where the second key press fell in Exp 1b;
     H2 keeps all series on it.
   - **Check with simulated observers:** a serial observer whose second ball came 420–660 ms late gave estimates of
     about 545–575 ms; a parallel observer's series all fell within about ±90 ms of the line.
   - **Measurable range:** delays are only measurable up to about the largest offset plus *c*. With ±400 ms offsets
     that's about 540 ms, so the simulated serial delays were cut off there. To measure H1-sized delays, include late
     offsets of +600 to +800 ms (e.g. −400, −200, 0, 200, 400, 600, 800), and keep the offsets balanced so late flashes
     don't become predictable. Points beyond the tested range show as hollow dots.
   - **Pooling participants:** fit *d* per participant (random effects), or pool judgments across participants and
     bootstrap by participant.
4. **Which ball is "second"?** Unlike Exp 1b, the response order does not reveal which ball the participant simulated first. Approaches:
   - Split by the ball that **truly lands first vs second** (`landing_rank`). People may simulate the earlier-landing ball first, but this is not guaranteed.
   - **Within-trial pattern.** H1 predicts that in a two-ball trial, at most one ball is judged accurately and the other is biased. Compare against how often both are correct or both biased, given the one-ball accuracy.
   - Fit a mixture model per participant: each two-ball trial has one ball delayed by *s* (with *s* estimated), versus a model with no delay. Compare the two models.
5. **Order of asking** (`ask_order`) is random. A bias that depends on ask order rather than on landing would point to a readout or memory effect, not to the imagination.
6. **Controls:**
   - The perception-control version (seen) should show no difference between one and two balls.
   - Movement type (cannonball vs wall ball) and true impact time go in as covariates.

## Caveats

- **The flash is information.** The first flash can recalibrate or interrupt the simulation of the other ball. With early offsets it can arrive before the other ball's imagined landing. Consider checking whether the second flash in time (not the second ball simulated) is judged differently.
- **Location gives a cue.** The flash marks the true landing spot, which reveals the trajectory's end point. That spot is the same in all three offset conditions, so it doesn't tell participants whether the timing is right.
- **H2 has two versions:** a motor bottleneck and a conscious-access/decision bottleneck. Making judgments after both flashes removes the motor part, but each judgment is still a decision. If H2 holds, a follow-up could ask about only one ball per trial, cued after the flashes.
- **Response options.** A three-way choice with ±300 ms is coarse. If the effect is small, use more offsets (e.g. −400, −200, 0, 200, 400) and fit psychometric functions. Offsets must stay at or above −400 ms so that every flash comes after the freeze.
- **Ceiling.** A ±300 ms difference may be easy even in two-ball trials if *s* is small. Pilot first and adjust the offsets.

## Check with a simulated observer

In a headless run of the task, a simulated serial (H1) observer behaved as follows:
- One-ball trials: 100% correct.
- Two-ball trials: 67% correct, and about half of on-time flashes were judged "too early".

So the design and the end-of-session table pick up the H1 signature. An H2 observer would show the same accuracy in one-ball and two-ball trials.

## Files

- `tasks/tracking.html`: replication of Exp 1 (1b by default; 1a and the Exp 2 perception control are options).
- `tasks/impact-judgment.html`: this variant.
- Data: one CSV row per trial, with `left_*` / `right_*` columns per ball. Key columns: `offset_ms`, `truth`, `response`, `correct`, `landing_rank`, `ask_order`, `flash_onset_ms`, plus `n_balls`.
