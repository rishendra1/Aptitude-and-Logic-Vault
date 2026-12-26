---
title: "Base and Complement Multiplication"
section: mental-math
difficulty: easy
time_saved: "10 to 15 seconds per problem"
tags: [mental-math, multiplication, base-method]
---

# Base and Complement Multiplication

> [Back to Mental Math](../README.md) | [Vault Home](../../README.md)

> **Core Idea:** Measure how far two numbers sit from a nearby power of 10 ($B$), cross-combine for the left half, and multiply the deviations for the right half.

## Why It Works

Write both numbers as $(B + a)$ and $(B + b)$:

$$(B + a)(B + b) = B(B + a + b) + ab$$

- Left half = $B + a + b$ (which equals either $(B+a)+b$ or $(B+b)+a$).
- Right half = $ab$ (always padded or carried to the exact number of zeros in $B$).

## Visual Layout

```text
      Number   Deviation (Base 100)
      ------   --------------------
        97              -3    \   /  Cross-combine: 97 - 6 = 91
      x 94              -6     \ /   (check: 94 - 3 = 91)
      -----------------------------
       Left     |  Right (2 digits)
        91      |  (-3) x (-6) = 18  -->  9118
```

## Decision Flow for Right Half

```text
Multiply deviations (a x b)
           |
           +--> Negative?     --> Borrow 1 from Left, add Base to Right
           +--> Too short?    --> Pad left side of Right with 0s
           +--> Too long?     --> Carry extra leftmost digit(s) to Left
           +--> Exact width?  --> Join Left and Right directly
```

## Worked Examples

1. **Both below 100:** $96 \times 92 \rightarrow (-4, -8) \rightarrow 88 \mid 32 \rightarrow$ **`8832`**.
2. **Padding required:** $98 \times 97 \rightarrow (-2, -3) \rightarrow 95 \mid 06 \rightarrow$ **`9506`**.
3. **Carry-over:** $112 \times 109 \rightarrow (+12, +9) \rightarrow 121 \mid 108 \rightarrow$ **`12208`**.
4. **Opposite signs:** $104 \times 97 \rightarrow (+4, -3) \rightarrow 101 \mid -12 \rightarrow 100 \mid 88 \rightarrow$ **`10088`**.
5. **Base 1000:** $994 \times 988 \rightarrow (-6, -12) \rightarrow 982 \mid 072 \rightarrow$ **`982072`**.

## Practice Set

1. $95 \times 93$
2. $99 \times 94$
3. $106 \times 95$
4. $997 \times 991$

<details>
<summary>Check Answers</summary>

1. `8835`
2. `9306`
3. `10070`
4. `988027`

</details>
