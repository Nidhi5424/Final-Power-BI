# 🎓 Student Performance Dashboard – Academic & Behavioral Insights

> **Author :** NIDHI PATEL  
> **Tool :** Microsoft Power BI Desktop  
> **Theme :** University-Style Light (Blue + Teal Palette)

---

## 📘 Overview
This Power BI dashboard analyzes students’ **academic performance**, **attendance**, and **behavioral records** to help institutions monitor progress and identify areas of improvement.  
It combines data from four CSV files using one-to-many relationships based on `StudentID`.

---

## 🧩 Dataset Files

| File | Description | Key Columns |
|:--|:--|:--|
| `Students.csv` | Student details | StudentID, Name, Gender, Class, Section |
| `Scores.csv` | Exam scores & terms | StudentID, Subject, ExamType, Score, MaxScore, Term |
| `Attendance.csv` | Daily attendance | StudentID, Date, Status, Reason |
| `Behavior.csv` | Behavior records | StudentID, Date, BehaviorType, Notes |

> All datasets were cleaned (duplicates removed, dates parsed, nulls filled, `PercentScore` added).

---

## ⚙️ Data Model

**Relationships**

```
Students (1)
 ├─▶ Scores (many)
 ├─▶ Attendance (many)
 └─▶ Behavior (many)
```

**Cross filter direction :** Single  
**Key field :** `StudentID`

---

## 🧠 DAX Measures Used

```DAX
Total Students = DISTINCTCOUNT(Students[StudentID])

Avg Percent = DIVIDE(SUM(Scores[Score]), SUM(Scores[MaxScore]), 0)

Attendance % =
VAR present = CALCULATE(COUNTROWS(Attendance), Attendance[Status] = "Present")
VAR total   = COUNTROWS(Attendance)
RETURN DIVIDE(present, total, 0)

Total Behavior Records = COUNTROWS(Behavior)

Unique Behavior Types = DISTINCTCOUNT(Behavior[BehaviorType])

Performance Category =
VAR pct = DIVIDE(SUM(Scores[Score]), SUM(Scores[MaxScore]), 0)
RETURN SWITCH(TRUE(),
    pct >= 0.8, "High",
    pct >= 0.6, "Medium",
    "Low"
)
```

---

## 📊 Dashboard Structure

### **Page 1 – Academic Overview**
| Visual | Field(s) Used | Description |
|:--|:--|:--|
| KPI – Total Students | `Total Students` | Total unique students |
| KPI – Average % Score | `Avg Percent` | Overall academic average |
| KPI – Average Attendance | `Attendance %` | Average attendance ratio |
| Bar Chart | Scores[Subject], Avg Percent | Average score per subject |
| Line Chart | Scores[Term], Avg Percent | Performance trend across terms |
| Table | Students + measures | Name, Class, Section, Avg %, Category |
| Slicers | Class, Section, Subject, Term | Interactive filters |
| Footer | “Created by NIDHI PATEL” | Bottom-right label |

---

### **Page 2 – Behavioral Insights**
| Visual | Field(s) Used | Description |
|:--|:--|:--|
| KPI – Total Behaviors | `Total Behavior Records` | All behavior entries |
| KPI – Unique Behavior Types | `Unique Behavior Types` | Distinct types observed |
| Donut Chart | Behavior[BehaviorType] | Distribution of behavior categories |
| Bar Chart | Students[Class], Behavior[BehaviorType] | Behavior count per class |
| Table | Students + Behavior | Name, Class, Date, Type, Notes |
| Navigation Button | → Academic Overview | Bookmark switch |

---

### **Page 3 – Student Profile (Drillthrough)**
| Visual | Field(s) Used | Description |
|:--|:--|:--|
| Cards | Name, Class, Gender, Avg Percent | Student summary |
| Line Chart | Attendance[Date], Attendance % | Attendance trend |
| Bar Chart | Scores[Subject], Avg Percent | Subject-wise performance |
| Table | Behavior[Date], Type, Notes | Behavior history |
| Back Button | Navigation | Return to main page |

---

## 🎨 Theme Settings (University Style)
| Property | Value |
|:--|:--|
| Background | #ffffff (White) |
| Accent Color | #0f4c81 (University Blue) |
| Secondary | #2a9d8f (Teal) |
| Font | Segoe UI / Arial |
| Conditional Colors | High = Green  •  Medium = Yellow  •  Low = Red |

---

## 📱 Mobile Layout
Compact view with:
- Top KPI cards (Total Students, Avg % Score, Attendance %)  
- Mini bar chart for subjects  
- Donut chart for behavior types  

---

## 🔄 Interactivity
- **Synced Slicers** (Class, Section, Subject, Term) across pages  
- **Drillthrough** from tables → Student Profile  
- **Bookmarks & Buttons** for navigation  
- **Tooltips** show mini cards on hover  

---

## 🧭 Steps to Recreate the Dashboard
1. Open **Power BI Desktop**.  
2. Load the four CSV files from the `Datasets` folder.  
3. Verify data types (text, number, date).  
4. Create relationships exactly as shown above.  
5. Create the six DAX measures listed in this README.  
6. Add the visuals to each page per the Dashboard Structure.  
7. Import the University-Style theme (or set colors manually).  
8. Insert footer text: “Created by NIDHI PATEL”.  
9. Save as `Student Performance Dashboard.pbix`.  
10. Export PDF / Screenshots for submission or GitHub.  

---

## 📸 Screenshots (Recommended for README)
| Screenshot | Description |
|:--|:--|
| `academic_dashboard.png` | Main Academic Overview |
| `behavioral_dashboard.png` | Behavioral Insights page |
| `student_profile.png` | Drillthrough profile view |
| `data_model.png` | Relationship diagram |
| `dax_measures.png` | List of all DAX formulas |
| `mobile_layout.png` | Mobile layout preview |

---

## 🗂️ Folder Structure

```
Student_Performance_PowerBI_Project/
├── 📊 Student Performance Dashboard.pbix
├── 📁 Datasets/
│   ├── Students.csv
│   ├── Scores.csv
│   ├── Attendance.csv
│   └── Behavior.csv
├── 🖼️ Screenshots/
│   ├── academic_dashboard.png
│   ├── behavioral_dashboard.png
│   ├── student_profile.png
│   ├── data_model.png
│   ├── dax_measures.png
│   └── mobile_layout.png
└── 📘 README.md
```

---

## 🧾 Insights Example
- Higher attendance (> 85%) directly correlates with high academic scores.  
- Classes with more behavioral records show lower average percentages.  
- Term-wise improvement visible in senior classes (10 & 12).  

---

## ✅ Submission Summary
- Theme : University-Style Light  
- Pages : 3 (Academic Overview, Behavioral Insights, Student Profile)  
- Interactivity : Slicers + Bookmarks + Drillthrough + Tooltips  
- Footer : *Created by NIDHI PATEL*  

---

### ✨ End of README
