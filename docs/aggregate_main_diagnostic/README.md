# Aggregate-Main NILM Diagnostic Notes

This branch is supplementary and separate from the active-cycle benchmark pull request. It is a concise research archive for readers who want to understand the earlier broader aggregate-main NILM exploration.

The original broader goal was:

```text
aggregate main stream
-> event detection
-> appliance assignment
-> state reconstruction
```

In that route, the system sees only the aggregate `main` channel at test time. It must find candidate events, pair them into appliance episodes, assign appliance identity, and reconstruct sample-level ON/OFF state.

The diagnostic finding is that event-level appliance signal exists, but full aggregate-main NILM is bottlenecked by event detection, event pairing, unknown and background loads, cross-house transfer, and event-to-state reconstruction.

This explains why the immediate deliverable was narrowed to the ACACE/Han-style active-cycle event benchmark. The current benchmark PR completes the cleaner active-cycle event-signature route first. This supplementary archive documents the gap between clean event classification and deployable aggregate-main NILM, plus a possible path forward.

This is not a failure report and does not criticize the original active-cycle direction. It records what was learned from the stricter aggregate-main route and why a clean reference benchmark is a sensible first deliverable.
