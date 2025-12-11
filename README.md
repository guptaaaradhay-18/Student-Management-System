# Student Management System (C++)

A simple **console-based Student Management System** built in **C++** using **object-oriented programming** and **file handling** to manage student records such as name, roll number, course, email, contact number, and address. 

---

## Features

- 📁 **Add new student record** with validation for:
  - Roll number format
  - Email address format
  - 10-digit contact number  
- 📄 **Display all student records** in a readable format with pagination after every few entries.  
- ✏️ **Modify an existing record** by roll number (shows current details and lets you update them).  
- 🔍 **Search for a student** by roll number and view full details.  
- 🗑️ **Delete a student record** safely with confirmation and temp-file based rewriting.  
- 💾 Data is stored persistently in a text file (`studentRecord.txt`) using a custom delimiter (`|||`).  

---

## Tech Stack

- Language: **C++ (C++11 or later)**
- Standard Library: `iostream`, `fstream`, `string`, `regex`, `limits`, `cstdlib`
- Platform: Works on Windows and Linux (uses `system("cls")` / `system("clear")` for screen clearing).  

---

## Project Structure

```text
.
├── StudentMS.cpp        # Main source file with Student class and menu logic
├── studentRecord.txt    # Data file storing student records (auto-created if not present)
└── tempRecord.txt       # Temporary file used for modify/delete operations
```
---

Each line in **studentRecord.txt** represents one student and is stored in the following format:

name ||| roll_no ||| course ||| email_id ||| contact_no ||| address

## How to Build and Run

### 1. Compile

Using g++:

g++ StudentMS.cpp -o StudentMS

### 2. Run
./StudentMS      # Linux / macOS
StudentMS.exe    # Windows

--- 

## Usage

On running the program, you will see a menu-driven interface:

-----------------------------
| STUDENT MANAGEMENT SYSTEM |
-----------------------------
 1. Enter New Record
 2. Display Record
 3. Modify Record
 4. Search Record
 5. Delete Record
 6. Exit

Choose an Option:

Choose an option (1–6) and follow the prompts.

Records are automatically saved to **studentRecord.txt** and persist across runs.

---

## Possible Improvements

Add sorting/filtering by name, course, or roll number.

Export data to CSV format.

Add more robust input validation and error messages.

Port to a GUI (Qt / SFML) or web interface for better UX.
