# 📊 TalentGap Intelligence & Future Workforce Readiness

An interactive **Power BI** dashboard built on the **O\*NET 31.0** database to explore which skills the job market values most, how skill expectations scale across preparation tiers (**Job Zones**), and how ready someone is to transition from one role to another—alongside the tools that are hot right now.

---

## 🎯 What It Answers
* 📈 **Market Demand:** Which skills and occupations carry the highest demand?
* 🎓 **Prep Levels:** How do required skill levels shift from **Job Zone 1** (little prep) to **Job Zone 5** (extensive prep)?
* 🚀 **Career Transitions:** When moving from **Job A** to **Job B**, what is the **Readiness %** and which skills have the biggest **TalentGap**?
* 💻 **Future Tools:** Which software tools and categories are **Hot** across job postings or **In Demand** for a target role?

---

## 🖥️ Inside the 4 Pages
1. **🏠 Workforce Overview:** Core KPIs, Job Zone breakdown, and top-ranked skills and roles.
2. **🧠 Skill Intelligence:** Importance (`1–5`) vs. Skill Level (`0–7`) scatter plot, `% High Importance Skills`, and a Job Zone skill heat map.
3. **🧭 Career Transition:** Pick a `Current Job` and `Target Occupation` to view `Readiness %`, `TalentGap by Skill`, and target-role software.
4. **⚡ Technology & Future Skills:** `Hot Technologies Count`, `Hot Tech %`, `In Demand Tech %`, and top tech categories by Job Zone.

---

## 🛠️ Built With
* **Data:** O\*NET 31.0 (`Occupation Data`, `Essential Skills`, `Transferable Skills`, `Job Zones`, `Software Skills`).
* **Power Query & Modeling:** Pivoted `IM` (Importance) and `LV` (Level) into columns, combined all 35 skills, and connected tables via `SOC Code`—leaving `Current` and `Target` occupation slicers disconnected (`TREATAS` in DAX) for independent role-to-role comparison.
* **Key Metrics:** `Skill Demand Index (0–100)`, `% High-Prep Occupations` (Zones 4–5), `TalentGap (0–7)`, and `Readiness %`.

---

## ⚠️ Note & Quick Setup
* **Keep in mind:** O\*NET tracks standardized **job requirements**, not individual resumes. Select one `Current Job` and one `Target Occupation` on Page 3 for accurate results.
* **Run locally:** Place the O\*NET Excel files in one folder, open the `.pbix` file in **Power BI Desktop**, update paths under **Transform data > Data source settings** if needed, and click **Close & Apply**.
```[cite: 2]
