# 11. Container With Most Water

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow.svg)
![Language](https://img.shields.io/badge/Language-Python%203-blue.svg)
![Approach](https://img.shields.io/badge/Approach-Two%20Pointers-brightgreen.svg)
![Time Complexity](https://img.shields.io/badge/Time-O(N)-orange.svg)
![Space Complexity](https://img.shields.io/badge/Space-O(1)-green.svg)

---

## 📌 Problem Overview

Given an integer array `height` of length `n`, representing `n` vertical lines drawn on the x-axis from `(i, 0)` to `(i, height[i])`.

Find two lines that together with the x-axis form a container that holds the **maximum amount of water**.

> **Constraint Note:** You may not slant the container.

---

## 🎯 Visualizing the Problem

### Example 1

```text
  Height
    8 |     █                   █
    7 |     █                   █       █
    6 |     █   █               █       █
    5 |     █   █       █       █       █
    4 |     █   █       █   █   █       █
    3 |     █   █       █   █   █   █   █
    2 |     █   █   █   █   █   █   █   █
    1 | █   █   █   █   █   █   █   █   █
      +-----------------------------------
Index:  0   1   2   3   4   5   6   7   8
