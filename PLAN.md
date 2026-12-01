# Prototype plan

## 1. UI
Create a SwiftUI iPhone app with three tappable controls, animated leading/trailing alignment, Left / Auto / Right override, and a debug panel. Persist the override. Add a simulated predictor for UI tests.

## 2. Instrumentation
Use CMMotionManager device motion at 50–100 Hz. Maintain a rolling buffer; detect stationary-to-moving transitions and capture approximately 1 second of motion. Record timestamps, gravity, user acceleration, rotation rate and attitude. Label each trial explicitly with the actual hand, independently of predictions. Export JSON or CSV via share sheet. Keep the app foregrounded and awake during trials.

## 3. Baseline
Start with roll, lateral acceleration and rotational trajectory features. Determine their sign empirically. Compare a heuristic with logistic regression. Use a separate held-out session for testing; avoid leakage between windows of the same pickup. Use an uncertain state and retain the previous layout when uncertain. Debounce changes; never override manual mode.

## 4. Test
Collect 50–100 pickups per hand across table positions, pockets, sitting and standing. Start with a smaller pilot. Include ordinary gestures, two-handed pickups and hand transfers as negative or exploratory cases. Report confusion matrix, coverage, accuracy among accepted predictions, latency and false switches per minute. Proposed targets: 90% accepted accuracy, high coverage, under 1.5 seconds latency. Report actual results even if poor.

## 5. Deliver
Build and test on a physical iPhone. Document limitations, battery impact and reproducible commands. No background pickup detection in v1.
