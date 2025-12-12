# 🎓 **JNTUH University Database Management System**

## 📚 **Overview**
This repository contains a comprehensive collection of SQL tables, stored procedures, and sample data for a university database management system. The system manages various aspects of university operations including courses, students, faculty, scholarships, placements, and administrative functions.

---

## 🗄️ **Database Schema**

### **Table 1: Course Management**
```sql
CREATE TABLE course(
    course_id NUMBER PRIMARY KEY,
    course_name VARCHAR(100),
    dept VARCHAR(20)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE jntuh_course(
    c_id IN NUMBER,
    c_name IN VARCHAR2,
    d_name IN VARCHAR2
) IS
BEGIN
    INSERT INTO course(course_id, course_name, dept)
    VALUES(c_id, c_name, d_name);
END;
```

**Sample Data:**
```sql
BEGIN
    jntuh_course(101, 'C Programming', 'CSE');
    jntuh_course(102, 'Data Structures', 'CSE');
    jntuh_course(103, 'Microprocessors', 'ECE');
    jntuh_course(104, 'Digital Circuits', 'EEE');
    jntuh_course(105, 'DBMS', 'IT');
    jntuh_course(106, 'OS', 'CSE');
    jntuh_course(107, 'Communication Theory', 'ECE');
    jntuh_course(108, 'Power Systems', 'EEE');
    jntuh_course(109, 'Java Programming', 'IT');
    jntuh_course(110, 'Mathematics', 'Common');
END;
```

---

### **Table 2: Supply Management**
```sql
CREATE TABLE supply(
    supply_id NUMBER(30) PRIMARY KEY,
    student_id NUMBER(20),
    subject VARCHAR(50),
    status VARCHAR(20)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE insert_supply(
    s_id IN NUMBER,
    st_id IN NUMBER,
    sub IN VARCHAR2,
    s_status IN VARCHAR2
) IS
BEGIN
    INSERT INTO supply(supply_id, student_id, subject, status)
    VALUES(s_id, st_id, sub, s_status);
END;
```

**Sample Data:**
```sql
BEGIN
    insert_supply(1, 3, 'Mathematics', 'Pending');
    insert_supply(2, 4, 'Microprocessors', 'Pending');
    insert_supply(3, 5, 'OS', 'Pending');
    insert_supply(4, 1, 'NA', 'Cleared');
    insert_supply(5, 2, 'NA', 'Cleared');
    insert_supply(6, 3, 'Data Structures', 'Pending');
    insert_supply(7, 4, 'Digital Circuits', 'Pending');
    insert_supply(8, 5, 'DBMS', 'Pending');
    insert_supply(9, 3, 'Java Programming', 'Pending');
    insert_supply(10, 4, 'Power Systems', 'Pending');
END;
```

---

### **Table 3: Scholarship Management**
```sql
CREATE TABLE scholarship(
    scholarship_id NUMBER(10) PRIMARY KEY,
    student_id NUMBER(10),
    scholarship_type VARCHAR(50),
    amount DECIMAL(10,4)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE scholarship_table(
    scholar_id IN NUMBER,
    s_id IN NUMBER,
    s_type IN VARCHAR2,
    amt IN DECIMAL
) IS
BEGIN
    INSERT INTO scholarship(Scholarship_id, student_id, scholarship_type, amount)
    VALUES(scholar_id, s_id, s_type, amt);
END;
```

**Sample Data:**
```sql
BEGIN
    scholarship_table(1, 1, 'Merit', 10000);
    scholarship_table(2, 2, 'Sports', 8000);
    scholarship_table(3, 3, 'Merit', 10000);
    scholarship_table(4, 4, 'SC/ST', 12000);
    scholarship_table(5, 5, 'EWS', 9000);
    scholarship_table(6, 1, 'Internship', 5000);
    scholarship_table(7, 2, 'NCC', 6000);
    scholarship_table(8, 3, 'Project', 4000);
    scholarship_table(9, 4, 'Merit', 11000);
    scholarship_table(10, 5, 'Sports', 7000);
END;
```

---

### **Table 4: Student Information**
```sql
CREATE TABLE student(
    student_id NUMBER(10) PRIMARY KEY,
    name VARCHAR(50),
    dept VARCHAR(50),
    year NUMBER(10)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE jntuh_student(
    st_id IN NUMBER,
    na IN VARCHAR2,
    d_name IN VARCHAR2,
    yr IN NUMBER
) IS
BEGIN
    INSERT INTO student(student_id, name, dept, year)
    VALUES(st_id, na, d_name, yr);
END;
```

**Sample Data:**
```sql
BEGIN
    jntuh_student(1, 'Ravi', 'CSE', 4);
    jntuh_student(2, 'Anil', 'ECE', 4);
    jntuh_student(3, 'Kiran', 'CSE', 3);
    jntuh_student(4, 'Sneha', 'EEE', 4);
    jntuh_student(5, 'Divya', 'IT', 2);
    jntuh_student(6, 'Raju', 'CSE', 1);
    jntuh_student(7, 'Lakshmi', 'IT', 2);
    jntuh_student(8, 'Pooja', 'ECE', 3);
    jntuh_student(9, 'Nikhil', 'EEE', 4);
    jntuh_student(10, 'Sunil', 'CSE', 3);
END;
```

---

### **Table 5: Certificate Management**
```sql
CREATE TABLE certificates(
    cert_id NUMBER(10) PRIMARY KEY,
    student_id NUMBER(10),
    requested_on DATE,
    status VARCHAR(20)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE jntuh_certificates(
    c_id IN NUMBER,
    s_id IN NUMBER,
    req_on IN DATE,
    st IN VARCHAR2
) IS
BEGIN
    INSERT INTO certificates(cert_id, student_id, requested_on, status)
    VALUES(c_id, s_id, req_on, st);
END;
```

**Sample Data:**
```sql
BEGIN
    jntuh_certificates(1, 1, TO_DATE('2025-06-01', 'YYYY-MM-DD'), 'Approved');
    jntuh_certificates(2, 2, TO_DATE('2025-06-01', 'YYYY-MM-DD'), 'Approved');
    jntuh_certificates(3, 3, TO_DATE('2025-06-01', 'YYYY-MM-DD'), 'Rejected');
    jntuh_certificates(4, 4, TO_DATE('2025-06-01', 'YYYY-MM-DD'), 'Rejected');
    jntuh_certificates(5, 5, TO_DATE('2025-06-01', 'YYYY-MM-DD'), 'Rejected');
    jntuh_certificates(6, 6, TO_DATE('2025-06-01', 'YYYY-MM-DD'), 'Pending');
    jntuh_certificates(7, 7, TO_DATE('2025-06-01', 'YYYY-MM-DD'), 'Pending');
    jntuh_certificates(8, 8, TO_DATE('2025-06-01', 'YYYY-MM-DD'), 'Approved');
    jntuh_certificates(9, 9, TO_DATE('2025-06-01', 'YYYY-MM-DD'), 'Rejected');
    jntuh_certificates(10, 10, TO_DATE('2025-06-01', 'YYYY-MM-DD'), 'Pending');
END;
```

---

### **Table 6: Placement Records**
```sql
CREATE TABLE placements(
    placement_id NUMBER(10) PRIMARY KEY,
    student_id NUMBER(10),
    company_name VARCHAR(50),
    package_lpa DECIMAL(10,4)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE place_table(
    p_id IN NUMBER,
    s_id IN NUMBER,
    comp_name IN VARCHAR2,
    pack_lpa IN DECIMAL
) IS
BEGIN
    INSERT INTO placements(placement_id, student_id, company_name, package_lpa)
    VALUES(p_id, s_id, comp_name, pack_lpa);
END;
```

**Sample Data:**
```sql
BEGIN
    place_table(1, 1, 'TCS', 6.5);
    place_table(2, 2, 'Infosys', 7.0);
    place_table(3, 3, 'Wipro', 5.5);
    place_table(4, 6, 'TCS', 6.0);
    place_table(5, 7, 'Capgemini', 6.2);
    place_table(6, 8, 'CTS', 5.8);
    place_table(7, 10, 'HCL', 5.5);
    place_table(8, 4, 'NA', 0);
    place_table(9, 5, 'NA', 0);
    place_table(10, 9, 'NA', 0);
END;
```

---

### **Table 7: Library Book Management**
```sql
CREATE TABLE Books(
    book_id NUMBER(10) PRIMARY KEY,
    student_id NUMBER(10),
    title VARCHAR(100),
    issue_date DATE
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE b_table(
    b_id IN NUMBER,
    s_id IN NUMBER,
    tit IN VARCHAR2,
    iss_dt IN DATE
) IS
BEGIN
    INSERT INTO Books(book_id, student_id, title, issue_date)
    VALUES(b_id, s_id, tit, iss_dt);
END;
```

**Sample Data:**
```sql
BEGIN
    b_table(1, 1, 'DBMS Concepts', TO_DATE('2025-03-01', 'YYYY-MM-DD'));
    b_table(2, 2, 'Digital Circuits', TO_DATE('2025-03-02', 'YYYY-MM-DD'));
    b_table(3, 3, 'OS Concepts', TO_DATE('2025-03-03', 'YYYY-MM-DD'));
    b_table(4, 4, 'Java Programming', TO_DATE('2025-03-04', 'YYYY-MM-DD'));
    b_table(5, 5, 'Maths Basics', TO_DATE('2025-03-05', 'YYYY-MM-DD'));
    b_table(6, 6, 'Python Programming', TO_DATE('2025-03-06', 'YYYY-MM-DD'));
    b_table(7, 7, 'Communication Systems', TO_DATE('2025-03-07', 'YYYY-MM-DD'));
    b_table(8, 8, 'OS Concepts', TO_DATE('2025-03-08', 'YYYY-MM-DD'));
    b_table(9, 9, 'DBMS Concepts', TO_DATE('2025-03-09', 'YYYY-MM-DD'));
    b_table(10, 10, 'Maths Basics', TO_DATE('2025-03-10', 'YYYY-MM-DD'));
END;
```

---

### **Table 8: Faculty Information**
```sql
CREATE TABLE Faculty(
    faculty_id NUMBER(10),
    name VARCHAR(50),
    dept VARCHAR(50)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE f_table(
    f_id IN NUMBER,
    f_name IN VARCHAR2,
    d_name IN VARCHAR2
) IS
BEGIN
    INSERT INTO Faculty(faculty_id, name, dept)
    VALUES(f_id, f_name, d_name);
END;
```

**Sample Data:**
```sql
BEGIN
    f_table(1, 'Dr.Rao', 'CSE');
    f_table(2, 'Dr.Reddy', 'ECE');
    f_table(3, 'Dr.Swamy', 'EEE');
    f_table(4, 'Dr.Meena', 'IT');
    f_table(5, 'Dr.Kiran', 'CSE');
    f_table(6, 'Dr.Latha', 'ECE');
    f_table(7, 'Dr.Priya', 'EEE');
    f_table(8, 'Dr.Arjun', 'IT');
    f_table(9, 'Dr.Anitha', 'CSE');
    f_table(10, 'Dr.Vinay', 'ECE');
END;
```

---

### **Table 9: Course Catalog**
```sql
CREATE TABLE Courses(
    course_id NUMBER(10) PRIMARY KEY,
    course_name VARCHAR(100),
    dept VARCHAR(20)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE c_table(
    c_id IN NUMBER,
    c_name IN VARCHAR2,
    d_name IN VARCHAR2
) IS
BEGIN
    INSERT INTO Courses(course_id, course_name, dept)
    VALUES(c_id, c_name, d_name);
END;
```

**Sample Data:**
```sql
BEGIN
    c_table(101, 'C Programming', 'CSE');
    c_table(102, 'Data Structures', 'CSE');
    c_table(103, 'Microprocessors', 'ECE');
    c_table(104, 'Digital Circuits', 'EEE');
    c_table(105, 'DBMS', 'IT');
    c_table(106, 'OS', 'CSE');
    c_table(107, 'Communication Theory', 'ECE');
    c_table(108, 'Power Systems', 'EEE');
    c_table(109, 'Java Programming', 'IT');
    c_table(110, 'Mathematics', 'Common');
END;
```

---

### **Table 10: Activity Coordination**
```sql
CREATE TABLE Coordination(
    coordination_id NUMBER(10),
    student_id NUMBER(10),
    faculty_id NUMBER(10),
    activity VARCHAR(100)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE c_table(
    co_id IN NUMBER,
    s_id IN NUMBER,
    f_id IN NUMBER,
    act IN VARCHAR
) IS
BEGIN
    INSERT INTO Coordination(coordination_id, student_id, faculty_id, activity)
    VALUES (co_id, s_id, f_id, act);
END;
```

**Sample Data:**
```sql
BEGIN
    c_table(1, 1, 1, 'Mini Project');
    c_table(2, 2, 2, 'Main Project');
    c_table(3, 3, 3, 'Event Coordinator');
    c_table(4, 4, 4, 'Seminar');
    c_table(5, 5, 1, 'Workshop');
    c_table(6, 6, 2, 'Internship');
    c_table(7, 7, 3, 'Cultural Event');
    c_table(8, 8, 4, 'Research Paper');
    c_table(9, 9, 5, 'Industrial Visit');
    c_table(10, 10, 6, 'Bootcamp');
END;
```

---

### **Table 11: Hall Ticket Management**
```sql
CREATE TABLE Hall_Ticket (
    ticket_id INT PRIMARY KEY,
    student_id INT,
    valid VARCHAR(5)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE insert_hall_ticket(
    t_id IN NUMBER,
    st_id IN NUMBER,
    v_valid IN VARCHAR2
) IS
BEGIN
    INSERT INTO Hall_Ticket(ticket_id, student_id, valid)
    VALUES(t_id, st_id, v_valid);
END;
```

**Sample Data:**
```sql
BEGIN
    insert_hall_ticket(101, 1, 'Yes');
    insert_hall_ticket(102, 2, 'Yes');
    insert_hall_ticket(103, 3, 'No');
    insert_hall_ticket(104, 4, 'Yes');
    insert_hall_ticket(105, 5, 'No');
    insert_hall_ticket(106, 6, 'Yes');
    insert_hall_ticket(107, 7, 'Yes');
    insert_hall_ticket(108, 8, 'Yes');
    insert_hall_ticket(109, 9, 'Yes');
    insert_hall_ticket(110, 10, 'Yes');
END;
```

---

### **Table 12: Examination Records**
```sql
CREATE TABLE Exam(
    exam_id NUMBER(10),
    student_id NUMBER(10),
    subject VARCHAR(50),
    marks NUMBER(10)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE et(
    e_id IN NUMBER,
    s_id IN NUMBER,
    sub IN VARCHAR2,
    mar IN NUMBER
) IS
BEGIN
    INSERT INTO Exam(exam_id, student_id, subject, marks)
    VALUES(e_id, s_id, sub, mar);
END;
```

**Sample Data:**
```sql
BEGIN
    et(1, 1, 'DBMS', 85);
    et(2, 1, 'OS', 78);
    et(3, 1, 'C Programming', 88);
    et(4, 2, 'Microprocessors', 75);
    et(5, 2, 'Communication Theory', 81);
    et(6, 2, 'Mathematics', 90);
    et(7, 3, 'Data Structures', 35);
    et(8, 3, 'OS', 20);
    et(9, 3, 'Maths', 28);
    et(10, 4, 'Digital Circuits', 32);
END;
```

---

### **Table 13: ID Card Management**
```sql
CREATE TABLE ID_Card(
    card_id NUMBER(10) PRIMARY KEY,
    student_id NUMBER(10),
    issued VARCHAR(5)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE id_table(
    c_id IN NUMBER,
    s_id IN NUMBER,
    iss IN VARCHAR2
) IS
BEGIN
    INSERT INTO ID_Card(card_id, student_id, issued)
    VALUES(c_id, s_id, iss);
END;
```

**Sample Data:**
```sql
BEGIN
    id_table(1, 1, 'Yes');
    id_table(2, 2, 'Yes');
    id_table(3, 3, 'No');
    id_table(4, 4, 'Yes');
    id_table(5, 5, 'No');
    id_table(6, 6, 'Yes');
    id_table(7, 7, 'Yes');
    id_table(8, 8, 'Yes');
    id_table(9, 9, 'No');
    id_table(10, 10, 'Yes');
END;
```

---

### **Table 14: Faculty Salary Management**
```sql
CREATE TABLE Salary(
    salary_id NUMBER(10) PRIMARY KEY,
    faculty_id NUMBER(10),
    amount DECIMAL(10,4),
    paid_on DATE
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE s_tab(
    sal_id IN NUMBER,
    f_id IN NUMBER,
    amt IN DECIMAL,
    paid IN DATE
) IS
BEGIN
    INSERT INTO Salary(salary_id, faculty_id, amount, paid_on)
    VALUES(sal_id, f_id, amt, paid);
END;
```

**Sample Data:**
```sql
BEGIN
    s_tab(1, 1, 75000, TO_DATE('2025-06-01', 'YYYY-MM-DD'));
    s_tab(2, 2, 74000, TO_DATE('2025-06-01', 'YYYY-MM-DD'));
    s_tab(3, 3, 76000, TO_DATE('2025-06-01', 'YYYY-MM-DD'));
    s_tab(4, 4, 73000, TO_DATE('2025-06-01', 'YYYY-MM-DD'));
    s_tab(5, 5, 72000, TO_DATE('2025-06-01', 'YYYY-MM-DD'));
    s_tab(6, 6, 78000, TO_DATE('2025-06-01', 'YYYY-MM-DD'));
    s_tab(7, 7, 71000, TO_DATE('2025-06-01', 'YYYY-MM-DD'));
    s_tab(8, 8, 80000, TO_DATE('2025-06-01', 'YYYY-MM-DD'));
    s_tab(9, 9, 79000, TO_DATE('2025-06-01', 'YYYY-MM-DD'));
    s_tab(10, 10, 77000, TO_DATE('2025-06-01', 'YYYY-MM-DD'));
END;
```

---

### **Table 15: Library Inventory**
```sql
CREATE TABLE Books_table(
    stock_id NUMBER(10) PRIMARY KEY,
    title VARCHAR(100),
    quantity NUMBER(10)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE B_tab(
    st_id IN NUMBER,
    tit IN VARCHAR2,
    quantin IN NUMBER
) IS
BEGIN
    INSERT INTO Books_table(stock_id, title, quantity)
    VALUES(st_id, tit, quantin);
END;
```

**Sample Data:**
```sql
BEGIN
    B_tab(1, 'DBMS Concepts', 4);
    B_tab(2, 'Digital Circuits', 2);
    B_tab(3, 'OS Concepts', 5);
    B_tab(4, 'Java Programming', 3);
    B_tab(5, 'Maths Basics', 6);
    B_tab(6, 'Python Programming', 5);
    B_tab(7, 'Communication Systems', 4);
    B_tab(8, 'Data Structures', 5);
    B_tab(9, 'Power Systems', 3);
    B_tab(10, 'C Programming', 6);
END;
```

---

### **Table 16: Late Fee Management**
```sql
CREATE TABLE Late_Fee(
    fee_id NUMBER(10) PRIMARY KEY,
    student_id NUMBER(10),
    amount_due DECIMAL(10,4),
    status VARCHAR(20)
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE ltab(
    fid IN NUMBER,
    s_id IN NUMBER,
    a_due IN NUMBER,
    stat IN VARCHAR2
) IS
BEGIN
    INSERT INTO Late_Fee(fee_id, student_id, amount_due, status)
    VALUES(fid, s_id, a_due, stat);
END;
```

**Sample Data:**
```sql
BEGIN
    ltab(1, 1, 0, 'Paid');
    ltab(2, 2, 0, 'Paid');
    ltab(3, 3, 100, 'Unpaid');
    ltab(4, 4, 150, 'Unpaid');
    ltab(5, 5, 200, 'Unpaid');
    ltab(6, 6, 0, 'Paid');
    ltab(7, 7, 0, 'Paid');
    ltab(8, 8, 0, 'Paid');
    ltab(9, 9, 100, 'Unpaid');
    ltab(10, 10, 0, 'Paid');
END;
```

---

### **Table 17: Library Card Management**
```sql
CREATE TABLE Library_Card(
    card_id NUMBER(10) PRIMARY KEY,
    student_id NUMBER(10),
    card_no VARCHAR(10),
    issue_date DATE
);
```

**Stored Procedure:**
```sql
CREATE OR REPLACE PROCEDURE lib_tab(
    ca_id IN NUMBER,
    s_id IN NUMBER,
    cno IN VARCHAR2,
    iss_dt IN DATE
) IS
BEGIN
    INSERT INTO Library_Card(card_id, student_id, card_no, issue_date)
    VALUES(ca_id, s_id, cno, iss_dt);
END;
```

**Sample Data:**
```sql
BEGIN
    lib_tab(1, 1, 'LC101', TO_DATE('2024-08-01', 'YYYY-MM-DD'));
    lib_tab(2, 2, 'LC102', TO_DATE('2024-08-01', 'YYYY-MM-DD'));
    lib_tab(3, 3, 'LC103', TO_DATE('2024-08-01', 'YYYY-MM-DD'));
    lib_tab(4, 4, 'LC104', TO_DATE('2024-08-01', 'YYYY-MM-DD'));
    lib_tab(5, 5, 'LC105', TO_DATE('2024-08-01', 'YYYY-MM-DD'));
    lib_tab(6, 6, 'LC106', TO_DATE('2024-08-01', 'YYYY-MM-DD'));
    lib_tab(7, 7, 'LC107', TO_DATE('2024-08-01', 'YYYY-MM-DD'));
    lib_tab(8, 8, 'LC108', TO_DATE('2024-08-01', 'YYYY-MM-DD'));
    lib_tab(9, 9, 'LC109', TO_DATE('2024-08-01', 'YYYY-MM-DD'));
    lib_tab(10, 10, 'LC110', TO_DATE('2024-08-01', 'YYYY-MM-DD'));
END;
```

---

## 🚀 **Features**

- **Comprehensive Database Schema**: 17 interconnected tables covering all aspects of university operations
- **Stored Procedures**: Efficient data insertion procedures for each table
- **Sample Data**: Realistic data sets for testing and development
- **Academic Management**: Course, student, and faculty management systems
- **Financial Tracking**: Scholarship, salary, and fee management
- **Library System**: Book inventory and card management
- **Administrative Functions**: Certificate, placement, and coordination tracking

## 🛠️ **Technologies Used**

- **Database**: Oracle Database
- **Language**: SQL/PL-SQL
- **Procedures**: Stored Procedures for data manipulation
- **Data Types**: Comprehensive use of NUMBER, VARCHAR2, DATE, and DECIMAL types

## 📊 **Database Relationships**

The database is designed with proper relationships between:
- Students and their academic records
- Faculty and department assignments
- Courses and department mappings
- Financial records and student/faculty associations
- Administrative functions and user management

## 🔧 **Getting Started**

1. **Clone the repository**
2. **Set up Oracle Database environment**
3. **Execute the CREATE TABLE statements**
4. **Run the stored procedure creation scripts**
5. **Insert sample data using the provided procedures**

## 📝 **License**

This project is open source and available under the MIT License.

---

## 👨‍💻 **Contributors**

- **JNTUH University Database Team**
- **Database Administrators**
- **Academic Staff**

---

*Last Updated: December 2024*
