# Development Log

This supplementary package records the broad direction of the aggregate-main exploration without including raw intermediate files.

## Route

The aggregate-main route explored whether appliance state could be inferred from the mixed `main` stream through event detection, episode pairing, appliance assignment, and sample-level reconstruction.

## What Became Clear

Event-level signal was present. However, the deployable sample-level task was limited by several non-classifier stages:

* aggregate events were noisy;
* positive and negative edges were not always paired cleanly;
* unknown loads created ambiguous episodes;
* house-heldout transfer was uneven;
* event labels did not directly imply full-episode ON state.

## Why The Project Narrowed

The immediate benchmark was narrowed to the ACACE/Han-style active-cycle event route so the project could first establish a clean event-signature result. That route is easier to explain, easier to reproduce, and closer to the original active-cycle demonstration.

## How To Use This Package

Use these notes as background for the gap between active-cycle event classification and deployable aggregate-main NILM. They are not intended as a pull request payload for the active-cycle benchmark branch unless maintainers explicitly want supplementary context.
