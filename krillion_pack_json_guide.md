# Krillion: Science Dive — Custom Pack JSON Format

Use this guide to create, edit, or LLM-generate custom question packs for **Krillion: Science Dive**.

---

## 1. How to Use a Custom Pack

1. Save your pack as a `.json` file in your repo (for example, `packs/chemical-reactions.json`).
2. Load it in either of two ways:
   - **URL Parameter (Recommended for Hosting):** Append `?pack=` to your teacher URL:
     ```text
     https://mrlynchwams.github.io/krillion/?teacher=1&pack=packs/chemical-reactions.json
     ```
   - **Teacher Studio:** Unlock the Teacher Command Deck, open **Category Studio**, and click **Import JSON**.

---

## 2. JSON Structure

A standard dive uses **7 prompts** (maximum 700 points / 7,000 m), though any number of prompts in the `prompts` array will work.

```json
{
  "title": "Unit 4: Chemical Reactions",
  "prompts": [
    {
      "prompt": "Name a common chemical compound or molecule.",
      "tiers": {
        "10": [
          "Water|H2O",
          "Carbon Dioxide|CO2",
          "Sodium Chloride|Salt|Table Salt|NaCl"
        ],
        "15": [
          "Hydrogen Peroxide|H2O2",
          "Baking Soda|Sodium Bicarbonate|NaHCO3"
        ],
        "30": [
          "Vinegar|Acetic Acid",
          "Hydrochloric Acid|HCl",
          "Ozone|O3"
        ],
        "60": [
          "Sulfuric Acid|H2SO4",
          "Calcium Carbonate|Chalk|CaCO3"
        ],
        "85": [
          "Sodium Hydroxide|Lye|NaOH",
          "Silicon Dioxide|Quartz|SiO2"
        ],
        "100": [
          "Copper Sulfate|CuSO4",
          "Potassium Nitrate|KNO3",
          "Sodium Thiosulfate",
          "Barium Sulfate"
        ]
      }
    }
  ]
}
```

### Required Fields
- **`title`** *(string)*: Name of the pack shown in the dropdown and IterātED Dive Log.
- **`prompts`** *(array)*: List of prompt objects (typically 7).
  - **`prompt`** *(string)*: The question displayed to students.
  - **`tiers`** *(object)*: Maps the six point keys (`"10"`, `"15"`, `"30"`, `"60"`, `"85"`, `"100"`) to arrays of accepted answer strings.

---

## 3. Rarity Tiers Reference

| Key | Tier Name | Points | Depth Added | Design Guidelines |
| :--- | :--- | :---: | :---: | :--- |
| `"10"` | **Plankton** | 10 | 100 m | Top-of-mind, ultra-common answers almost every student thinks of first. |
| `"15"` | **Too Clever** | 15 | 150 m | Predictable "smart" answers students pick trying to outsmart the game (e.g., *Plasma* or *Uranium*). |
| `"30"` | **Schooler** | 30 | 300 m | Solid, recognizable 8th-grade vocabulary. |
| `"60"` | **Rare** | 60 | 600 m | Uncommon or less obvious valid curriculum terms. |
| `"85"` | **Deep Cut** | 85 | 850 m | Obscure or specialist answers. |
| `"100"` | **One in a Krillion** | 100 | 1,000 m | Valid entries almost nobody recalls under a 25-second clock. |

> **Note:** The first **4 entries** in tier `"100"` are automatically displayed to students as *"100-pt One in a Krillion Examples"* after each round and on their final Dive Log.

---

## 4. Aliases, Spelling & Matching Rules

- **Aliases (`|` pipe separator):** Put the official display name **first**, followed by any accepted synonyms, formulas, or abbreviations separated by `|`:
  ```json
  "Aluminum|Aluminium|Al"
  ```
  If a student types `Al`, the game accepts it and displays **Accepted: "Aluminum"**.
- **Case & Punctuation:** Ignored automatically (`co2`, `CO2`, and `C.O.2` all match).
- **Plurals:** Simple trailing `s` variations match automatically (`Proton` matches `Protons`).
- **Typo Tolerance (Fuzzy Matching):**
  - Words/aliases **1–4 characters** long require an exact match (prevents chemical symbols like `Na` and `Ne` from colliding).
  - Words/aliases **5–8 characters** long allow **1 typo**.
  - Words/aliases **9+ characters** long allow **2 typos**.
- **Duplicate Answers:** Tiers are checked from `"100"` down to `"10"`, so avoid placing the same answer in multiple tiers.

---

## 5. Quick Validation Checklist

- Use **double quotes** (`"`) for all keys and strings (standard JSON).
- No **trailing commas** after the last item in an array or object.
- Include at least a few entries in `"100"` for every prompt so the end-of-round example box is always populated.
- You can also build or edit packs visually in the **Teacher Category Studio** and click **Export JSON** to guarantee valid formatting.