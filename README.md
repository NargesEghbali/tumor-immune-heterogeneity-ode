# Heterogeneity in Cell-Mediated Immune Response (Mini-project)

This repository contains a mini-project on a simplified tumor–immune ODE model with **ab initio heterogeneity**:
two tumor subtypes (**T1** wild-type, **T2** mutant) and two effector subtypes (**E1** innate NK, **E2** adaptive CD8+).


---

## Files (read this first)

1) **`code.ipynb`**  
   Main notebook: *all code + all plots* (full reproducible pipeline).


2) **`report.pdf`**  
   PDF export of the code (for submission/printing).

3) **`Heterogeneity _CellMediated_ImmuneResponse.pdf`** 
   The original project/assignment description (problem statement + tasks).



---

## 1) Problem statement (baseline model)

![ODE model interaction diagram](images\equations.png)

*Figure: Interaction schematic of the ODE tumor–immune model (T1, T2, E1, E2).*
**Key assumptions**
- Exponential tumor growth (baseline), prey–predator killing, NK baseline source `p1`
- Effector exhaustion after repeated encounters
- Saturating recruitment via Michaelis–Menten (Holling type-II)
- Adaptive cells do **not** recognize/attack the mutant phenotype `T2`

---

## 2) Task 1 — Explain the ODEs (what each term means)

- **Growth:** `g1*T1`, `g2*T2` (heterogeneity via `g1 != g2`)
- **Killing:** `-a11*E1*T1`, `-a12*E2*T1`, `-a21*E1*T2`
- **Baseline E1 source:** `+p1`
- **Natural death:** `-d1*E1`, `-d2*E2`
- **Exhaustion:** `-e1*(T1+T2)*E1`, `-e2*T1*E2`
- **Recruitment:** `r1*(T1+T2)/(s1+T1+T2)*E1`, `r2*T1/(s2+T1)*E2`
- **Cross-stimulation:** `+r3*(T1+T2)*E1`

---

## 3) Task 2 — Improve the tumor growth model (logistic + competition)

We replace exponential growth with logistic growth and add asymmetric competition:

![Improved tumor growth equations](images\Competitive.png)

## 4) Task 3 — Why Michaelis–Menten recruitment?

Recruitment rises ~linearly at low tumor burden but **saturates** at high tumor burden due to limited antigen presentation/signaling:

- Low tumor (`T << s`): `≈ (r/s) * T * E`
- High tumor (`T >> s`): `≈ r * E`

---

## 5) Task 4 — Simulations + sensitivity analyses (main results)

### 5.1 Dormancy & escape
Total tumor volume: `T(t) = T1(t) + T2(t)`

- The model generates a **dormancy** phase followed by **escape** (rapid growth).

**[PLACEHOLDER: insert total tumor plot]**
![total tumor plot](images\totaltumorvolume.png)

**Dormancy sensitivity (local):** high sensitivity parameters were:
- `g1, K1, a11, d1, e1, r1, E1(0)`

Interpretation: dormancy is controlled by the balance of **wild-type tumor growth** vs. **innate immune strength/persistence**.

**[PLACEHOLDER: insert dormancy sensitivity table/bar chart]**

### 5.2 Critical NK threshold
Sweeping initial NK cells `E1(0)` shows two fates (escape vs control). Critical value:

```text
E1(0)* ≈ 1.065 x 10^7 cells
```

**[PLACEHOLDER: insert phase plot and below/above-threshold trajectories]**

### 5.3 Final tumor volume sensitivity
Final tumor volume sensitivity did **not** show any high-sensitivity parameter; strongest were **moderate**:
- `K1, e1, r1, d1, E1(0), a11, g1`

Reason: long-term dynamics approach carrying capacity, so intermediate differences shrink.

**[PLACEHOLDER: insert final-volume sensitivity table]**



## References
- Alvarez RF, Barbuto JAM, Venegeroles R. *J Theor Biol.* 2019;471:42–50.
- Kuznetsov VA, Makalkin IA, Taylor MA, Perelson AS. *Bull Math Biol.* 1994;56(2):295–321.
- Eladdadi A, Kim P, Mallet D. *Mathematical Models of Tumor-Immune System Dynamics.* Springer; 2014.
