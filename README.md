# SUUMATCH

> **SUUMATCH is the mobile-first version of SUUMAP.**

SUUMAP helps users explore where to live. SUUMATCH turns that experience into a faster, phone-friendly matching flow: enter your life boundaries, discover your Room DNA, and receive a personalized rental ranking.

**Find a room worth falling for.**

**Online Demo:** <https://jiahuicui394-alt.github.io/ddd/>

---

## What is SUUMATCH?

SUUMATCH is a mobile-first housing matching experience for international students and residents looking for a home in Tokyo.

Traditional rental platforms expect users to already know which station, layout, and neighborhood they want. SUUMATCH starts from questions newcomers can answer:

- How much do I ideally want to pay?
- What is the absolute maximum I can accept?
- Where do I commute?
- How long would I prefer the commute to be?
- Which places matter to my lifestyle?

It then combines real route data, listing information, and Room DNA preference learning to rank homes by personal utility.

---

## How It Works

| Stage | User experience | System output |
|---|---|---|
| **1. Set life boundaries** | Enter budget, commute target, work destination, and preferred places | Search targets and soft preferences |
| **2. Discover Room DNA** | Rank priorities, answer 5-point questions, and swipe sample homes | Personal weights for five housing dimensions |
| **3. Meet your matches** | Browse ranked listing cards | Match score, best benefit, and main compromise |

Only the **absolute budget ceiling** is a hard filter. Ideal budget, commute target, layout, and lifestyle preferences influence the score rather than automatically removing a home.

---

## English Interactive View

### Example user input

| Input | Example | Role |
|---|---:|---|
| Ideal monthly budget | ¥110,000 | Soft preference |
| Absolute budget ceiling | ¥130,000 | Hard filter |
| Target commute | 35 minutes | Soft preference |
| Commute destination | Roppongi Hills | Door-to-door route calculation |
| Preferred place | Shibuya | Lifestyle-access calculation |

### Room DNA interactions

| Interaction | Example | What it learns |
|---|---|---|
| Priority ranking | Commute → Price → Room → Lifestyle → Quality | Initial weight order |
| 5-point question | Shorter commute ← 1 2 3 4 5 → Better lifestyle | Pairwise trade-offs |
| Listing Swipe | Like / dislike + reason | Preference calibration from behavior |

### Same homes, different Room DNA

<details open>
<summary><strong>🚆 Commute Optimizer</strong></summary>

**Weights:** Commute 35% · Lifestyle 20% · Price 18% · Room 17% · Quality 10%

**#1 Match: Nakano · 1K · 82%**

- Best benefit: 29-minute door-to-door commute
- Main compromise: ¥8,000 above the ideal budget

</details>

<details>
<summary><strong>💴 Budget Maximizer</strong></summary>

**Weights:** Price 40% · Commute 18% · Room 18% · Quality 12% · Lifestyle 12%

**#1 Match: Nerima · 1K · 79%**

- Best benefit: saves ¥18,000 against the ideal budget
- Main compromise: 44-minute commute

</details>

<details>
<summary><strong>🌃 Urban Explorer</strong></summary>

**Weights:** Lifestyle 40% · Commute 22% · Price 15% · Room 13% · Quality 10%

**#1 Match: Koenji · 1R · 83%**

- Best benefit: Shibuya is only 18 minutes away
- Main compromise: the 1R layout provides less separation

</details>

The listings remain the same. Room DNA changes the weights, which changes the global ranking.

---

## One Utility Model

Each eligible listing is converted into a five-dimensional feature matrix.

| Dimension | Main signals | User reference | Higher utility means |
|---|---|---|---|
| **Price** | Rent, management fee, total monthly cost, ideal-budget gap, ceiling margin | Ideal budget and absolute ceiling | Better affordability without crossing the ceiling |
| **Commute** | Station walk, rail time, transfers, transfer walking, destination walk, total door-to-door time | Commute destination and target time | A shorter and easier complete journey |
| **Room** | Layout, floor area, layout-match score, size difference, space per monthly yen | Preferred layouts, avoided layouts, desired size | A better room fit with sufficient space |
| **Quality** | Building age, structure, and equipment when available | Age tolerance and quality priority | A newer or better-equipped home |
| **Lifestyle** | Preferred-place time, supermarket walk, nearby supermarkets, convenience stores, and restaurants | Preferred places and amenity priorities | Easier access to daily needs and leisure |

For listing **i**, several signals are first combined inside each dimension:

> **Dimension Utility(i, d) = Σ [Normalized Signal(i, d, k) × Within-Dimension Weight(d, k)]**

This produces a listing vector:

> **Listing Utility Vector(i) = [Price, Commute, Room, Quality, Lifestyle]**

Room DNA produces the corresponding user-weight vector:

> **Match Score(i, user) = 100 × Σ [Dimension Utility(i, d) × Room DNA Weight(user, d)]**

AI does not calculate or modify the score. It only converts verified scoring facts into a clear explanation.

---

## Product Logic Diagram

```mermaid
flowchart LR
    U["User Input<br/>Ideal budget · hard ceiling<br/>Target commute · destinations"]

    D[("Supabase Database<br/>Price · layout · age<br/>coordinates · station walk<br/>nearby amenities")]

    T["Route Engine<br/>Home → station<br/>Rail · transfers<br/>Station → destination"]

    R["Room DNA<br/>Priority ranking<br/>5-point test · swipes"]

    H{"Within the hard<br/>budget ceiling?"}

    E["Utility Engine<br/>Feature matrix × personal weights"]

    G["Personalized Global Ranking<br/>96% → 93% → 89%"]

    A["AI Match Explanation<br/>Best benefit + main compromise"]

    U -->|"Destination and target"| T
    D -->|"Listing coordinates"| T

    U -->|"Absolute ceiling"| H
    D -->|"Listing price"| H

    H -->|"No"| X["Exclude listing"]
    H -->|"Yes"| E

    D -->|"Room, quality, lifestyle signals"| E
    T -->|"Time, walking, transfers"| E
    R -->|"Personal weight vector"| E

    E --> G
    G --> A
```

The ranking engine brings together three types of information:

| Input | Responsibility |
|---|---|
| **Supabase** | Stores listing facts, coordinates, station access, and prepared amenity indicators |
| **Route engine** | Calculates door-to-door travel time, walking, and transfers |
| **Room DNA** | Converts user interactions into personal feature weights |
| **Utility engine** | Calculates deterministic scores and global ranking |
| **AI** | Explains verified benefits and compromises |

---

## Data Sources

| Data | Source |
|---|---|
| Listings and prepared amenities | Supabase Mock / Demo data |
| Commute and walking time | TravelTime route API |
| Station information | HeartRails Express |
| Place and POI suggestions | TravelTime and OpenStreetMap / Photon |

---

## Demo Disclaimer

> All homes displayed in the hackathon version are clearly labeled **Mock / Demo data**. They do not represent current rental availability and must not be used for rental enquiries or contracts.

---

## Product Promise

SUUMAP helps users understand **where they could live**.

SUUMATCH, its mobile-first matching experience, helps them decide:

> **Where should I live for the life I actually want?**

