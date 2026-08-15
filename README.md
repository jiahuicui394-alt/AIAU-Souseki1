# SUUMATCH

> **Find a room worth falling for.**

## English Interactive View

The GitHub version uses expandable Room DNA profiles. Open each profile to see how the same homes receive different weights, rankings, and explanations.

### 1. Set life boundaries

| Input | Example | Role |
|---|---:|---|
| Ideal monthly budget | ¥110,000 | Soft preference |
| Absolute budget ceiling | ¥130,000 | Only hard filter |
| Target commute | 35 minutes | Soft preference |
| Commute destination | Roppongi Hills | Door-to-door route calculation |
| Preferred place | Shibuya | Lifestyle access calculation |

### 2. Learn Room DNA

| Interaction | What the user does | What the system learns |
|---|---|---|
| Priority ranking | Orders price, commute, room, quality, and lifestyle | Initial weight order |
| 5-point test | Chooses between two lifestyle trade-offs | Pairwise weight adjustments |
| Listing Swipe | Likes or dislikes a sample home and selects a reason | Behavioral weight calibration |

### 3. Switch personas and compare the ranking

<details open>
<summary><strong>🚆 Commute Optimizer</strong> — open this profile</summary>

| Price | Commute | Room | Quality | Lifestyle |
|---:|---:|---:|---:|---:|
| 18% | **35%** | 17% | 10% | 20% |

| Rank | Listing | Match | Why |
|---:|---|---:|---|
| 1 | **Nakano · 1K · ¥118k** | **82%** | Best door-to-door commute: 29 minutes |
| 2 | Koenji · 1R · ¥108k | 79% | Balanced commute and lifestyle access |
| 3 | Nerima · 1K · ¥92k | 70% | Strong price, but a 44-minute commute |

> **Best benefit:** Nakano's 29-minute commute matches this user's strongest priority.  
> **Main compromise:** It costs ¥8,000 more than the ideal budget.

</details>

<details>
<summary><strong>💴 Budget Maximizer</strong> — open this profile</summary>

| Price | Commute | Room | Quality | Lifestyle |
|---:|---:|---:|---:|---:|
| **40%** | 18% | 18% | 12% | 12% |

| Rank | Listing | Match | Why |
|---:|---|---:|---|
| 1 | **Nerima · 1K · ¥92k** | **79%** | Saves ¥18,000 against the ideal budget |
| 2 | Koenji · 1R · ¥108k | 79% | Stays under the ideal budget |
| 3 | Nakano · 1K · ¥118k | 74% | Better commute, but higher monthly cost |

> **Best benefit:** Nerima offers the strongest monthly savings while keeping a 1K layout.  
> **Main compromise:** Its 44-minute commute is 9 minutes longer than the target.

</details>

<details>
<summary><strong>🌃 Urban Explorer</strong> — open this profile</summary>

| Price | Commute | Room | Quality | Lifestyle |
|---:|---:|---:|---:|---:|
| 15% | 22% | 13% | 10% | **40%** |

| Rank | Listing | Match | Why |
|---:|---|---:|---|
| 1 | **Koenji · 1R · ¥108k** | **83%** | Shibuya is only 18 minutes away |
| 2 | Nakano · 1K · ¥118k | 82% | Strong commute and lifestyle balance |
| 3 | Nerima · 1K · ¥92k | 67% | Lower price, but weaker lifestyle access |

> **Best benefit:** Koenji best matches an urban lifestyle centered on Shibuya.  
> **Main compromise:** The 1R layout does not fully separate the kitchen and living space.

</details>

The listings do not change. Room DNA changes the feature weights, which changes the global ranking.

---

## Product Logic Diagram

~~~mermaid
flowchart LR
    U["User input<br/>Ideal budget · hard ceiling<br/>Target commute · destinations"]
    D[("Supabase database<br/>Price · layout · age<br/>coordinates · station walk<br/>nearby amenities")]
    T["Route engine<br/>Door-to-door time<br/>walking · rail · transfers"]
    R["Room DNA<br/>Priority ranking<br/>5-point test · swipes"]
    H{"Within the<br/>hard budget ceiling?"}
    E["Utility engine<br/>Feature utility × personal weight"]
    G["Personalized global ranking<br/>96% → 93% → 89%"]
    A["AI match explanation<br/>Best benefit + main compromise"]

    U -->|"destination + target"| T
    D -->|"listing coordinates"| T
    U -->|"absolute ceiling"| H
    D -->|"housing + lifestyle facts"| H
    H -->|"No"| X["Exclude listing"]
    H -->|"Yes"| E
    T -->|"time · walking · transfers"| E
    R -->|"personal weights"| E
    E --> G
    G --> A
~~~

**Match Score = 100 × Σ (listing feature utility × personal feature weight)**

- The absolute budget ceiling is the only hard filter.
- Supabase provides listing facts and coordinates.
- The route engine adds real travel metrics.
- Room DNA supplies the user's personal weights.
- The utility engine calculates the score; AI only explains verified results.

> All listings and scores shown above are **Mock / Demo data**.
