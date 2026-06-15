# Pipeline Overview

Conceptual aggregate-main NILM route:

```text
aggregate main power
-> candidate event detection
-> event pairing / episode construction
-> feature extraction
-> TM event classification
-> state tracking / reconstruction
-> sample-level NILM evaluation
```

## Aggregate Main Power

Attempted: use the aggregate `main` stream as the deployable input signal.

Worked: aggregate changes contain useful appliance evidence, especially for stronger events such as microwave and some fridge cycles.

Difficult: the aggregate stream mixes target appliances, non-target loads, background variation, and overlapping events.

## Candidate Event Detection

Attempted: edge-based event detection from the aggregate stream.

Worked: aggregate events gave broad coverage and motivated event-episode modelling.

Difficult: detector precision was weak. Many aggregate events are not clean target-appliance transitions.

## Event Pairing / Episode Construction

Attempted: pair aggregate positive and negative edges into candidate appliance episodes.

Worked: nearest-opposite pairing showed useful diagnostic headroom in an oracle audit.

Difficult: an aggregate episode may contain only part of an appliance ON interval, include multiple loads, or over-extend true activity.

## Feature Extraction

Attempted: aggregate statistics, event core features, episode-shape features, and pre/post context.

Worked: event-level features became trainable once per-appliance supported-house training sources were used.

Difficult: deployable aggregate-main features are noisier than appliance-derived active-cycle windows.

## TM Event Classification

Attempted: binary Tsetlin Machine ensembles and event-episode one-vs-rest classifiers.

Worked: the classifier learned useful event-level appliance signal in several settings.

Difficult: event classification alone did not produce a reliable sample-level state trace.

## State Tracking / Reconstruction

Attempted: temporal filters, event gates, and full-episode backfill.

Worked: some filters reduced false positives, and event evidence was useful as a guarded confirmation signal.

Difficult: an event label does not imply the appliance is ON for the whole aggregate episode. A deployable route likely needs a state tracker rather than naive full-episode backfill.

## Sample-Level NILM Evaluation

Attempted: natural house-heldout sample-level evaluation with per-appliance precision, recall, F1, and false-positive/false-negative counts.

Worked: this exposed the real deployability gap.

Difficult: sample-level NILM penalizes duration errors, missed state transitions, and spurious ON islands. Clean event attribution can be useful while sample-level reconstruction remains weak.
