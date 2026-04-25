# student-marks-calculator
# 🎯 Student Grade System

## Version 1 (Basic)

This is a simple Python project that calculates a student's grade based on marks input.

---

## 🚀 Features

* Takes marks as input from user
* Assigns grade based on conditions
* Displays performance message
* Covers full range (0–100)

---

## 🛠 Tech Used

* Python (Beginner Level)
* Conditional Statements (`if-elif-else`)
* User Input Handling

---

## 📊 Grade Logic

| Marks Range | Grade |
| ----------- | ----- |
| 90 – 100    | A     |
| 75 – 89     | B     |
| 60 – 74     | C     |
| 45 – 59     | D     |
| 35 – 44     | Pass  |
| Below 35    | Fail  |

---

## 📌 Learning Outcome

* Improved understanding of condition logic
* Learned how program flow works (`if → elif → else`)
* Practiced real-world problem solving

---

This project is part of my Python learning journey. I will keep improving it step by step.


### Code 
```python
print("hello")
marks=int(input("enter the marks: "))

if marks < 0 or marks > 100:
    print("Invalid marks entered")
elif marks >=90:
  print("GRADE A")
  print("CONGRATULATION")
elif marks >=75:
  print(" GRADE B")
  print("CONGRATULATION")
elif marks >=60:
  print("GRADE C")
  print("CONGRATULATION")
elif marks >=45:
  print("GRADE D")
  print("NEXT TIME DO WELL")
elif marks >=35:
  print("PASS")
  print("DO MORE WORK NEXT TIME")
elif marks <=35:
  print("FAIL")
  print("BETTER LUCK NEXT TIME")
