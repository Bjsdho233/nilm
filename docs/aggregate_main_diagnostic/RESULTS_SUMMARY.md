# Results Summary

This summary uses archived and known results only. It does not add new metrics.

## Round 7J

The clean aggregate-main baseline, `J2_clean_micro_dish`, reached mean macro F1 around `0.3781`.

Interpretation: appliance-specific sampling improved the stricter aggregate-main route, especially for microwave and dish washer, while avoiding some false-positive risks.

Caveat: this was still below `0.40` mean macro F1 and remains a sample-level aggregate-main result.

## Round 7K-A

The P2 nearest-opposite oracle audit reached macro F1 around `0.5175`.

Interpretation: aggregate event episodes contain meaningful headroom if complete episode evidence and ideal attribution are available.

Caveat: this was an oracle diagnostic, not a deployable model result.

## Round 8A

The event-episode TM v2 route reached best sample macro F1 around `0.2660` after sample-level metric repair.

Interpretation: event attribution had signal, but full-episode backfill was weak.

Caveat: an event label often means an episode contains appliance activity, not that the appliance is ON for the whole episode.

## Round 8B

The fridge/microwave reference event benchmark was strong, with macro F1 around `0.8751`. However, the event-gated hybrid pilot did not beat the J2 reference.

Interpretation: clean event classification can be strong, but hard gating is not enough for sample-level aggregate-main improvement.

Caveat: the strong reference event benchmark used appliance-derived event windows and is not deployable aggregate-main NILM.

## Round 8D-A

The clean active-cycle five-appliance benchmark reached H0 macro F1 around `0.9259`.

Interpretation: five real appliance active-cycle event signatures are highly separable with the final shape-plus feature set.

Caveat: H0 uses appliance-derived matched event windows and should not be presented as deployable aggregate-main performance.
