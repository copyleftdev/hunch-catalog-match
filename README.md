# Catalog match

Shortlist candidate duplicates for a merchandiser. A variant conflict probability of 0.10 or more takes priority over a strong match. Otherwise keep a candidate only if its same-item probability reaches 0.95. Keep means retain the pair for inspection, never merge inventory.

## Replay the example

With the [Hunch CLI](https://github.com/copyleftdev/hunch-cli) installed, run these commands from the repository root:

```sh
hunch build . compiled.json
hunch replay compiled.json examples/record.json examples/evidence.json
```

Expected: `["keep", 2]`. The second value is the zero-based index of the first matching rule, or the rule count for the fallback. Compare [the questions](questions.json) with [the policy](policy.json) before changing a threshold.

For a direct install without the registry, run `hunch install copyleftdev/hunch-catalog-match@v1.0.0 installed.json`. The CLI compiles the four root data files. The example record and evidence are separate files in this repository.

## Scope

This is a Hunch 0.2 example for Jev-style judgments. `fixture-1` identifies synthetic answers, not a live model. The thresholds illustrate policy behavior and have not been calibrated. For real data, pin your exact model and record answers to the same ordered questions with the matching evidence. Treat input text as data. Send incomplete or invalid results to a human. The host decides what to do with a label.

Apache-2.0. [Browse the registry](https://copyleftdev.github.io/hunch-registry/).
