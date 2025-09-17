# 🎓 School360 Dashboard  

## 📌 Overview  
The **School360 Dashboard** is an interactive Power BI solution designed to track and analyze **student performance, attendance, and behavior**.  
It provides school administrators, teachers, and stakeholders with actionable insights at both the **overall school level** and the **individual student level**.  

This project highlights how **data-driven education analytics** can improve decision-making and student outcomes.  

---

## ✨ Key Features  
- 📊 **Main Dashboard (School Overview)**  
  - Total Students, Average Score %, Average Attendance %  
  - Subject-wise Performance (% comparison across Math, English, Science, History, Geography)  
  - Behavior Distribution (e.g., Participative, Helpful, Late, Disruptive, Absent)  
  - Student Leaderboard (Performance Category with conditional formatting)  

- 👩‍🎓 **Student Detail Dashboard**  
  - Individual Student Profile (Name, ID, Section)  
  - Student Average Score % and Attendance %  
  - Subject & Term filters for detailed exploration  
  - Line chart showing score trends over Terms  
  - Behavior distribution for the selected student  
  - Attendance performance by Subject  

- 🧭 **Navigation Sidebar**  
  - Left-side icons for seamless navigation across pages  
  - Consistent theme with modern, gradient-based UI  

---

## 📷 Screenshots  

### 🔹 Main Dashboard (School Overview)  
<img width="1333" height="686" alt="Screenshot 2025-09-17 224923" src="https://github.com/user-attachments/assets/cbced12f-a614-446d-80d6-3ed6caefc222" />


### 🔹 Student Detail Dashboard  
<img width="1289" height="727" alt="Screenshot 2025-09-17 224948" src="https://github.com/user-attachments/assets/fe382fe7-d318-40db-9ed9-a23763b746a0" />


---

## 🛠️ Tech Stack  
- **Power BI Desktop** – Data modeling, DAX measures, and visualization  
- **DAX (Data Analysis Expressions)** – Custom calculations (Score %, Attendance %, Performance Category, ScoreColor, etc.)  
- **Excel / CSV** – Data source (Students, Scores, Attendance, Behavior)  

---

## 📑 DAX Measures (Highlights)  
Some of the key measures used in the dashboard:  

```DAX
-- Student Score %
Score % (row) = DIVIDE( Scores[Score], Scores[MaxScore], 0 )

-- Average Attendance %
Average Attendance = 
AVERAGEX (
    DISTINCT ( Students[StudentID] ),
    [Attendance % per Student]
)

-- Avg % per Subject
Avg % per Subject =
DIVIDE ( SUM ( Scores[Score] ), SUM ( Scores[MaxScore] ), 0 )


