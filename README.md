# 🎓 Student Management System

A simple **File-Based Student Management System** built in **Python** using **NumPy** and **Text File Handling**. This project allows users to manage student records with features like adding, updating, deleting, searching, and calculating statistics.

---

## 📌 Features

- ➕ Add New Student
- 📋 Display All Students
- 🔍 Search Student by ID
- ✏️ Update Student Details
- ❌ Delete Student Record
- 📊 Calculate Average Marks
- 🏆 Find Student(s) with Highest Marks
- 📉 Find Student(s) with Lowest Marks
- ✅ Input Validation
- 💾 File-Based Data Storage

---

## 🛠️ Technologies Used

- Python 3
- NumPy
- File Handling
- OS Module

---

## 📂 Project Structure

```
Student-Management-System/
│
├── app.py              # Main Python Program
├── students.txt        # Stores Student Records
├── README.md           # Project Documentation
```

---

## 🚀 How to Run

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/student-management-system.git
```

### 2️⃣ Open the Project Folder

```bash
cd student-management-system
```

### 3️⃣ Install NumPy

```bash
pip install numpy
```

### 4️⃣ Run the Program

```bash
python app.py
```

---

## 📄 Student Record Format

Each student is stored in the following format inside **students.txt**

```
StudentID,Name,Age,Course,Marks
```

Example

```
101,Ali,20,Artificial Intelligence,89.5
102,Ahmed,21,Computer Science,92
103,Sara,19,Software Engineering,85
```

---

## 📱 Menu

```
===== STUDENT MANAGEMENT SYSTEM =====

1. Add Student
2. Display Students
3. Search Student
4. Update Student
5. Delete Student
6. Average Marks
7. Highest Marks
8. Lowest Marks
9. Exit
```

---

## ✅ Input Validation

The system validates:

- Student ID must contain only numbers.
- Name must contain only alphabets.
- Age must be a positive integer.
- Course name must contain only alphabets.
- Marks must be between **0–100**.
- Duplicate Student IDs are not allowed.

---

## 📊 Functions Used

| Function | Description |
|----------|-------------|
| `add_student()` | Add a new student |
| `display_students()` | Display all students |
| `search_student()` | Search student by ID |
| `update_student()` | Update student information |
| `delete_student()` | Delete student record |
| `average_marks()` | Calculate average marks |
| `highest_marks()` | Show highest marks |
| `lowest_marks()` | Show lowest marks |

---

## 📸 Sample Output

```
===== STUDENT MANAGEMENT SYSTEM =====

1. Add Student
2. Display Students
3. Search Student
4. Update Student
5. Delete Student
6. Average Marks
7. Highest Marks
8. Lowest Marks
9. Exit

Enter Choice: 1

Enter Student ID: 101
Enter Name: Ali
Enter Age: 20
Enter Course: Artificial Intelligence
Enter Marks: 92

Student Added Successfully
```

---

## 📈 Future Improvements

- GUI using Tkinter
- Login Authentication
- SQLite/MySQL Database
- Export to Excel
- Search by Name
- Sort Students
- Attendance Management
- Grade Calculation
- REST API using Flask
- Web-Based Dashboard

---

## 🎯 Learning Outcomes

This project demonstrates:

- Python Programming
- Functions
- Loops and Conditions
- Exception Handling
- File Handling
- Input Validation
- NumPy Statistics
- CRUD Operations

---

## 👨‍💻 Author

**Faiz Abbas**

BS Artificial Intelligence Student

Superior University Gold Campus

GitHub: https://github.com/MoeidIrfan52

LinkedIn: https://www.linkedin.com/in/moeid-irfan-495088407/

---

## ⭐ Support

If you found this project helpful, please consider giving it a **⭐ Star** on GitHub!

---

## 📜 License

This project is created for **educational purposes** and is free to use and modify.
