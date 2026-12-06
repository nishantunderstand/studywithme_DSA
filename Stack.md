[[PepCoding Level]]

Level 1

https://crafterhack.com/practice-track?level=2&section=Stack+and+Queues


https://www.youtube.com/playlist?list=PL-Jc9J83PIiEyUGT3S8zPdTMYojwZPLUM



Greatest and Smallest in O(1) : Montonic Stack 


Next Greater Element  (Value or Index)
Next Smaller Element (Value or Index)


---
https://www.youtube.com/playlist?list=PLQ7ZAf76c0ZPLXXfyu8U_plhGMrKYBR8K


Bracket Balancing 

Parenthesis Balancing 



ODD + ODD = EVEN
ODD + EVEN = ODD
EVEN + ODD = ODD
EVEN + EVEN = EVEN


https://www.geeksforgeeks.org/problems/count-the-reversals0401/1


https://www.youtube.com/watch?v=FB6wSdPjVGw&list=PLQ7ZAf76c0ZPLXXfyu8U_plhGMrKYBR8K&index=4


https://www.youtube.com/watch?v=BNFBv1KtcDM&list=PLQ7ZAf76c0ZPLXXfyu8U_plhGMrKYBR8K&index=5&t=215s


---
Largest Area Histogram  



**Range Calculation**

| Condition                                 | Formula       | Example: LL = 2, UL = 5 |
| ----------------------------------------- | ------------- | ----------------------- |
| Both Excluded `(LL, UL)`                  | `UL - LL - 1` | `5 - 2 - 1 = 2`         |
| Both Included `[LL, UL]`                  | `UL - LL + 1` | `5 - 2 + 1 = 4`         |
| Lower Included, Upper Excluded `[LL, UL)` | `UL - LL`     | `5 - 2 = 3`             |
| Lower Excluded, Upper Included `(LL, UL]` | `UL - LL`     | `5 - 2 = 3`             |

**Remember:**
- Both excluded → `-1`
- Both included → `+1`
- One included, one excluded → No adjustment (`0`)



Sliding Window Maximum   🤔🤔🤔 



| Condition  | Meaning                                                 |
| ---------- | ------------------------------------------------------- |
| `s2 <= e1` | Overlapping (including touching endpoints)              |
| `s2 > e1`  | Non-overlapping                                         |
| `e1 < s2`  | Non-overlapping only if touching endpoints should merge |