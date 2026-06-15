# Future Work

## Aggregate-Main Event Classifier For Limited Appliance Subsets

Start with appliance subsets where aggregate event evidence is strongest, such as fridge and microwave. Avoid broad all-appliance grids until the event gate or state tracker has a clear design.

## State-Machine Tracker

Replace full-episode backfill with a causal state tracker. The tracker should maintain appliance ON/OFF state, merge nearby evidence, suppress short isolated islands, and terminate states using appliance-specific rules.

## Appliance-Specific Priors

Use duration, expected power range, minimum OFF time, and event symmetry priors per appliance. These priors should be fitted from training houses and evaluated on held-out houses.

## Few-Shot Or Calibration For New Houses

Cross-house transfer remains a limitation. A small calibration phase for a new house may improve thresholds, duration priors, or event confirmation rules without requiring a broad model search.

## Event-As-Gate Hybrid

Use event-positive evidence to confirm or strengthen nearby causal state estimates. Use event-negative evidence cautiously, mainly to suppress short or weak isolated ON islands.

## Deployment Timing

Pico deployment should wait until the event and feature pipeline is clearly defined. The active-cycle benchmark gives useful TM and feature evidence, but deployable aggregate-main NILM also needs stable event extraction and state reconstruction.
