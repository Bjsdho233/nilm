# Relation To The Round 8D Event Benchmark

The aggregate-main route tried to solve a deployable NILM problem from the mixed `main` stream. That route exposed several coupled bottlenecks:

* noisy event detection;
* imperfect event pairing;
* unknown and background loads;
* event labels that do not directly define ON/OFF state;
* cross-house transfer gaps.

Round 8D narrows the immediate deliverable to the ACACE/Han-style active-cycle benchmark. This is a useful scope reduction because it asks a cleaner question: when event windows are available, can appliance event signatures be separated well?

The answer is yes for the H0 five-appliance benchmark, which reached macro F1 around `0.9259`.

That result should be used as a reference benchmark, not as a claim that deployable aggregate-main NILM is solved. The aggregate-main route can continue later by reintroducing event discovery, guarded event evidence, and state tracking one piece at a time.
