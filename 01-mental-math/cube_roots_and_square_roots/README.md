---
title: "Fast Cube Roots and Square Roots"
section: mental-math
difficulty: medium
time_saved: "15 to 25 seconds per root"
tags: [mental-math, roots, estimation]
---

# Fast Cube Roots and Square Roots

> [Back to Mental Math](../README.md) | [Vault Home](../../README.md)

## Perfect Cube Root Method (Up to 6 Digits)

Every digit from `0` to `9` maps to a **unique** last digit in its cube:

```text
Cube ends in:   0   1   4   5   6   9   |   2 <-> 8     3 <-> 7
Root ends in:   0   1   4   5   6   9   |   8     2     7     3
```

1. Split off the last **3 digits** from the right.
2. Map the final digit to get the **units digit**.
3. Find the largest cube $\le$ the remaining left prefix to get the **tens digit**.

**Example:** $\sqrt[3]{175616}$ -> `175 | 616` -> prefix `175` gives `5`, last digit `6` gives `6` -> **`56`**.
