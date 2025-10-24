# math
Below is a **complete, step-by-step guide** to **inverse equations** (also called *inverse functions*) and **everything you need to master the topic**—from the basics to advanced applications. Think of it as a mini-textbook you can follow in order.

---

## 1. What Is an Inverse Equation?

| Term | Definition |
|------|------------|
| **Function** `f` | A rule that takes an input `x` and gives a unique output `y = f(x)`. |
| **Inverse function** `f⁻¹` | A rule that “undoes” `f`: if `y = f(x)`, then `x = f⁻¹(y)`. |
| **Inverse equation** | Solving `y = f(x)` **for `x`** in terms of `y`, i.e., finding `x = f⁻¹(y)`. |

**Notation tip:** We often swap variables at the end and write `y = f⁻¹(x)`.

---

## 2. When Does an Inverse **Exist**?

| Condition | Explanation |
|-----------|-------------|
| **One-to-one (injective)** | Every `y` comes from **exactly one** `x`. |
| **Onto (surjective)** | Every possible `y` in the range is hit. |
| **Horizontal-line test** | No horizontal line intersects the graph more than once. |

> **Quick test:** If you can draw a horizontal line that crosses the graph twice → **no inverse**.

---

## 3. How to Find an Inverse **Algebraically** (Step-by-Step)

### Procedure (works for **any** invertible function)

1. **Start with the equation** `y = f(x)`.
2. **Swap `x` and `y`** → `x = f(y)`.
3. **Solve for `y`** (isolate `y`).
4. **Write the result** as `y = f⁻¹(x)`.

### Example 1 – Linear
```
y = 3x + 5
```
1. Swap: `x = 3y + 5`  
2. Solve:  
   `x – 5 = 3y`  
   `y = (x – 5)/3`  
3. Inverse: **`f⁻¹(x) = (x – 5)/3`**

### Example 2 – Quadratic (restricted domain)
```
y = x² + 2,   x ≥ 0
```
1. Swap: `x = y² + 2`  
2. Solve:  
   `y² = x – 2`  
   `y = √(x – 2)`  *(we take **positive** root because original x ≥ 0)*  
3. Inverse: **`f⁻¹(x) = √(x – 2)`**, domain `x ≥ 2`.

### Example 3 – Rational
```
y = (2x + 3)/(x – 1)
```
1. Swap: `x = (2y + 3)/(y – 1)`  
2. Solve:  
   `x(y – 1) = 2y + 3`  
   `xy – x = 2y + 3`  
   `xy – 2y = x + 3`  
   `y(x – 2) = x + 3`  
   `y = (x + 3)/(x – 2)`  
3. Inverse: **`f⁻¹(x) = (x + 3)/(x – 2)`**

---

## 4. Graphical Relationship

| Property | Visual |
|----------|--------|
| **Symmetry** | The graphs of `f` and `f⁻¹` are **reflections over the line y = x**. |
| **Domain ↔ Range** | `Domain of f = Range of f⁻¹` <br> `Range of f = Domain of f⁻¹` |

**How to sketch the inverse:**
1. Plot `f(x)`.
2. Reflect every point `(a, b)` → `(b, a)` across `y = x`.
3. Or just swap `x` and `y` in the table of values.

---

## 5. Verifying an Inverse

**Algebraic check:**  
`f(f⁻¹(x)) = x` **and** `f⁻¹(f(x)) = x` (for all x in the respective domains).

**Example (from Example 1):**
```
f(x) = 3x + 5
f⁻¹(x) = (x – 5)/3

f(f⁻¹(x)) = 3*((x–5)/3) + 5 = (x–5) + 5 = x  ✓
f⁻¹(f(x)) = (3x+5–5)/3 = 3x/3 = x  ✓
```

---

## 6. Common Functions & Their Inverses (Memorize!)

| Function | Domain | Inverse | Domain of Inverse |
|----------|--------|---------|-------------------|
| `f(x) = ax + b` (a≠0) | ℝ | `f⁻¹(x) = (x – b)/a` | ℝ |
| `f(x) = xⁿ` (n odd) | ℝ | `f⁻¹(x) = x^(1/n)` | ℝ |
| `f(x) = √x` | [0,∞) | `f⁻¹(x) = x²` | [0,∞) |
| `f(x) = a^x` (a>0, a≠1) | ℝ | `f⁻¹(x) = log_a(x)` | (0,∞) |
| `f(x) = ln x` | (0,∞) | `f⁻¹(x) = e^x` | ℝ |
| `f(x) = sin x` | [-π/2, π/2] | `f⁻¹(x) = arcsin x` | [-1,1] |
| `f(x) = tan x` | (-π/2, π/2) | `f⁻¹(x) = arctan x` | ℝ |

---

## 7. Restrictions & Domain Issues

| Situation | What to Do |
|-----------|------------|
| **Quadratic** | Restrict to one branch (e.g., `x ≥ 0`). |
| **Rational with hole** | Exclude values that make denominator zero in **either** function. |
| **Trig functions** | Use principal intervals (e.g., `[-π/2, π/2]` for `arcsin`). |

---

## 8. Solving Equations Using Inverses

**General strategy:**  
If `f(x) = k`, then `x = f⁻¹(k)`.

### Example: Solve `e^{2x} = 7`
```
2x = ln 7
x = (1/2) ln 7 = ln √7
```

### Example: Solve `3 sin(2x) – 1 = 0`
```
sin(2x) = 1/3
2x = arcsin(1/3) + 2πk  or  π – arcsin(1/3) + 2πk
x = (1/2) [arcsin(1/3) + 2πk]  or  (1/2)[π – arcsin(1/3) + 2πk]
```

---

## 9. Composition & Inverse Chains

| Rule | Meaning |
|------|---------|
| `(f ∘ g)⁻¹ = g⁻¹ ∘ f⁻¹` | **Reverse order** |
| `(f⁻¹)⁻¹ = f` | Inverse of inverse is original |

---

## 10. Practice Toolkit (What to Drill)

| Skill | Exercise Type |
|-------|----------------|
| **Finding inverses** | Linear, quadratic, rational, exponential, log |
| **Domain/Range** | State both for `f` and `f⁻¹` |
| **Verification** | Check `f(f⁻¹(x))=x` |
| **Graphing** | Sketch `f`, reflect over `y=x`, label domains |
| **Solving equations** | Use inverse to isolate variable |
| **Word problems** | “Temperature conversion”, “scale models”, etc. |

---

## 11. One-Page Cheat Sheet (Copy-Paste)

```
INVERSE FUNCTION CHEAT SHEET
────────────────────────────────────
1. Swap x ↔ y
2. Solve for y
3. y = f⁻¹(x)

Exists ⇔ one-to-one (horizontal line test)

Verify: f(f⁻¹(x))=x and f⁻¹(f(x))=x

Common Pairs:
  ax+b          ↔ (x-b)/a
  x^n (n odd)   ↔ x^(1/n)
  √x            ↔ x² (x≥0)
  a^x           ↔ log_a x
  ln x          ↔ e^x
  sin x [-π/2,π/2] ↔ arcsin x
  tan x (-π/2,π/2) ↔ arctan x

Graphs symmetric over y=x
Domain_f = Range_f⁻¹
```

---

## 12. Final Mastery Checklist

- [ ] Find inverse of any algebraic function (linear, quadratic, rational).  
- [ ] State correct domain/range for both `f` and `f⁻¹`.  
- [ ] Verify algebraically and graphically.  
- [ ] Solve equations using inverses (exponential, log, trig).  
- [ ] Handle restricted domains confidently.  
- [ ] Explain why some functions have no inverse (e.g., `y = x²`).  

---

**You now know *everything* about inverse equations.**  
Practice 10–15 problems of each type, and you’ll be an expert in a week!  

*Need a specific example solved? Just ask.*
