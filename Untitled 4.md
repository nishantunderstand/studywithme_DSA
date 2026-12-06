

Yes! There is an issue with `if (e1 <= s2)` depending on how you structure the condition.

### **Correct logic**

```
if (s2 <= e1) {
    // Overlapping
} else {
    // Non-overlapping
}
```

### **Why?**

Consider:

```
intervals = [[1,3], [3,5]]
```

Here:

```
e1 = 3
s2 = 3
```

**Case 1:** `if (s2 <= e1)`

```
3 <= 3 → TRUE
```

Merge: `[1,5]`

**Case 2:** `if (e1 <= s2)`

```
3 <= 3 → TRUE
```

But this condition actually identifies non-overlapping intervals if you use it as the separation condition.

### **Remember**



**Interview tip:** For LeetCode 56, use `s2 <= e1` for overlap.