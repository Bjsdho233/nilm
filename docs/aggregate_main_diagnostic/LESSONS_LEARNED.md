# Lessons Learned

## The Classifier Was Not The Only Bottleneck

The earlier aggregate-main rounds show that the Tsetlin Machine classifier can learn useful appliance evidence. The harder problem is the surrounding pipeline: event detection, event pairing, label semantics, and state reconstruction.

## Clean Event Classification Is Easier Than Aggregate-Main Disaggregation

Active-cycle event classification starts from clean appliance event windows. Aggregate-main NILM must discover those windows from a mixed stream. That makes the input problem harder before classification even begins.

## Event Labels Do Not Directly Equal Sample-Level State

A positive event label can mean that an aggregate episode overlaps an appliance event. It does not necessarily mean the appliance is ON for the full episode duration.

## State Reconstruction Needs A Tracker

Full-episode backfill and hard event gates are too crude for the deployable route. A stronger design likely needs a causal state tracker that can confirm, merge, split, and terminate appliance state islands.

## Cross-House Transfer Remains Difficult

House-heldout evaluation exposed weaker generalization for some appliances. Dish washer and electric furnace were particularly sensitive to house differences and event context.

## Unknown Loads Matter

Aggregate-main power includes non-target appliances and background loads. These create false events, hide target transitions, and distort event-window features.

## Scope Reduction Was Useful

The active-cycle benchmark is a sensible first deliverable because it isolates event-signature separability from the harder deployable event-discovery and state-tracking problem.
