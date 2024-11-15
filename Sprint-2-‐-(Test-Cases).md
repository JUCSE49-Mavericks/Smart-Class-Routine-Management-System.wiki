# **Test Suite Documentation: Smart Class Routine Management System**



## Table of Contents
1. [Project Overview](#project-overview)

2. [Test Suite: Filter Syllabus](#test-suite-filter-syllabus)
   
   - [Course data is fetched successfully](#tc_001)
   - [Error is returned when the department is not found](#tc_002)
   - [Error is returned when the session is not found](#tc_003)
   - [Error is returned when the exam year is invalid](#tc_004)
   - [Error is returned when the course is not found](#tc_005)
   - [Error is returned when additional data fetch fails](#tc_006)
   - [Multiple chapters, objectives, and books are fetched correctly](#tc_007)
   - [Empty responses are returned for optional fields](#tc_008)
   -
   
3. [Test Suite: Schedule Class](#test-suite-schedule-class)
   - [Cancel Scheduled Class Test Cases](#1-cancel-scheduled-class-test-cases)
   - [Confirm Scheduled Class Test Cases](#2-confirm-scheduled-class-test-cases)
   - [Fetch Time Slots Test Cases](#3-fetch-time-slots-test-cases)
   - [Fetch Scheduled Classes Test Cases](#4-fetch-scheduled-classes-test-cases)
   - [Reschedule Class Test Cases](#5-reschedule-class-test-cases)

---
### **Project Name**: Smart Class Routine Management System  
**Project Overview**:  
The **Smart Class Routine Management System** is designed to help academic institutions efficiently manage and filter the syllabus data for various courses. It provides a user-friendly interface for faculty members and students to search and view course-related details like **course ID**, **course code**, **title**, **chapters**, and **learning outcomes**.

---

## **Test Suite: Filter Syllabus**

### **Test Case Details**

- **Module Name**: Filter Syllabus
- **Test Cases Designed By**: ***__Akila Nipo__***


## TC_001: Verify that course data is fetched successfully
| **Test Input** | **Expected Result** | **Actual Result** | **Status** |
|----------------|----------------------|--------------------|------------|
| **Department**: Computer Science & Engineering <br> **Session**: 2019-2020 <br> **Exam Year**: 2024 <br> **Course**: Data Structures | **Course ID**: 4 <br> **Course Code**: CSE 101 <br> **Course Title**: Data Structures <br> **Chapters**: ["Introduction"] <br> **Objectives**: ["Understand Algorithms"] <br> **Prerequisites**: ["Basic Programming"] <br> **Recommended Books**: [{"Book Title": "Data Structures by Knuth"}] <br> **Student Learning Outcomes**: ["Problem Solving"] | **Course ID**: 4 <br> **Course Code**: CSE 101 <br> **Course Title**: Data Structures <br> **Chapters**: ["Introduction"] <br> **Objectives**: ["Understand Algorithms"] <br> **Prerequisites**: ["Basic Programming"] <br> **Recommended Books**: [{"Book Title": "Data Structures by Knuth"}] <br> **Student Learning Outcomes**: ["Problem Solving"] | **Passed** |

---

## TC_002: Verify that an error is returned when the department is not found
| **Test Input** | **Expected Result** | **Actual Result** | **Status** |
|----------------|----------------------|--------------------|------------|
| **Department**: Cpmter Science and Engineering <br> **Session**: 2019-2020 <br> **Exam Year**: 2024 <br> **Course**: Data Structures | **Error**: Department not found | **Error**: Department not found | **Passed** |

---

## TC_003: Verify that an error is returned when the session is not found
| **Test Input** | **Expected Result** | **Actual Result** | **Status** |
|----------------|----------------------|--------------------|------------|
| **Department**: Computer Science & Engineering <br> **Session**: 20190-2020 <br> **Exam Year**: 2024 <br> **Course**: Data Structures | **Error**: Session not found | **Error**: Session not found | **Passed** |

---

## TC_004: Verify that an error is returned when the exam year is invalid
| **Test Input** | **Expected Result** | **Actual Result** | **Status** |
|----------------|----------------------|--------------------|------------|
| **Department**: Computer Science & Engineering <br> **Session**: 2019-2020 <br> **Exam Year**: 20240 <br> **Course**: Data Structures | **Error**: Exam year not found | **Error**: Exam year not found | **Passed** |

---

## TC_005: Verify that an error is returned when the course is not found
| **Test Input** | **Expected Result** | **Actual Result** | **Status** |
|----------------|----------------------|--------------------|------------|
| **Department**: Computer Science <br> **Session**: 2019-2020 <br> **Exam Year**: 2024 <br> **Course**: Dat Strcture | **Error**: Course not found | **Error**: Course not found | **Passed** |

---

## TC_006: Verify that an error is returned when additional data fetch fails
| **Test Input** | **Expected Result** | **Actual Result** | **Status** |
|----------------|----------------------|--------------------|------------|
| **Department**: Computer Science & Engineering <br> **Session**: 2019-2020 <br> **Exam Year**: 2024 <br> **Course**: Data Structures | **Error**: Failed to fetch chapters | **Error**: Failed to fetch chapters | **Passed** |

---

## TC_007: Verify that multiple chapters, objectives, and books are handled correctly
| **Test Input** | **Expected Result** | **Actual Result** | **Status** |
|----------------|----------------------|--------------------|------------|
| **Department**: Computer Science & Engineering <br> **Session**: 2019-2020 <br> **Exam Year**: 2024 <br> **Course**: Algorithms | **Course ID**: 5 <br> **Course Code**: CSE 102 <br> **Course Title**: Algorithms <br> **Chapters**: ["Sorting", "Searching", "Graphs"] <br> **Objectives**: ["Design algorithms", "Analyze complexity"] <br> **Prerequisites**: ["Data Structures"] <br> **Recommended Books**: [{"Book Title": "Introduction to Algorithms by Cormen"}, {"Book Title": "Algorithms by Sedgewick"}] <br> **Student Learning Outcomes**: ["Advanced Problem Solving", "Efficiency in Coding"] | **Course ID**: 5 <br> **Course Code**: CSE 102 <br> **Course Title**: Algorithms <br> **Chapters**: ["Sorting", "Searching", "Graphs"] <br> **Objectives**: ["Design algorithms", "Analyze complexity"] <br> **Prerequisites**: ["Data Structures"] <br> **Recommended Books**: [{"Book Title": "Introduction to Algorithms by Cormen"}, {"Book Title": "Algorithms by Sedgewick"}] <br> **Student Learning Outcomes**: ["Advanced Problem Solving", "Efficiency in Coding"] | **Passed** |

---

## TC_008: Verify that empty responses are returned for optional fields
| **Test Input** | **Expected Result** | **Actual Result** | **Status** |
|----------------|----------------------|--------------------|------------|
| **Department**: Computer Science & Engineering <br> **Session**: 2019-2020 <br> **Exam Year**: 2024 <br> **Course**: Operating Systems | **Course ID**: 6 <br> **Course Code**: CSE 201 <br> **Course Title**: Operating Systems <br> **Chapters**: ["Forking"] <br> **Objectives**: ["Analyze complexity"] <br> **Prerequisites**: [] <br> **Recommended Books**: [] <br> **Student Learning Outcomes**: ["Efficiency in Linux"] | **Course ID**: 6 <br> **Course Code**: CSE 201 <br> **Course Title**: Operating Systems <br> **Chapters**: ["Forking"] <br> **Objectives**: ["Analyze complexity"] <br> **Prerequisites**: [] <br> **Recommended Books**: [] <br> **Student Learning Outcomes**: ["Efficiency in Linux"] | **Passed** |

---
<p align="center">
<img src="images\TDD\TestCases\2.1.jpg">
</p>
<p align="center">
<img src="images\TDD\TestCases\2.2.jpg">
</p>
<p align="center">
<img src="images\TDD\TestCases\2.3.jpg">
</p>
<p align="center">
<img src="images\TDD\TestCases\2.4.jpg">
</p>



### **Modules**:
- **Schedule Syllabus**: Allows teachers to confirm, cancel and reschedule the previously scheduled classes.

---

## **Test Suite: Schedule Class**

### **Test Case Details**

- **Module Name**: Schedule Class
- **Test Cases Designed By**: ***__Rubayed All Islam__***


---

### 1. Cancel Scheduled Class Test Cases

| **Test Case**                    | **Description**                                             | **Input**                       | **Database Response**               | **Expected Status** | **Expected Message**                |
|----------------------------------|-------------------------------------------------------------|--------------------------------|------------------------------------|---------------------|------------------------------------|
| Cancel Scheduled Class (Success) | Should cancel the class successfully                        | `scheduled_class_id`: 1        | `affectedRows`: 1                  | 200                 | Class canceled successfully         |
| Cancel Class Not Found           | Should return 404 if class not found or already canceled    | `scheduled_class_id`: 2        | `affectedRows`: 0                  | 404                 | No class found to confirm           |
| Cancel Class DB Error            | Should return 500 on database error                         | `scheduled_class_id`: 3        | `dbError`: Database error          | 500                 | Failed to cancel class              |

---

### 2. Confirm Scheduled Class Test Cases

| **Test Case**                    | **Description**                                             | **Input**                       | **Database Response**               | **Expected Status** | **Expected Message**                |
|----------------------------------|-------------------------------------------------------------|--------------------------------|------------------------------------|---------------------|------------------------------------|
| Confirm Scheduled Class (Success)| Should confirm the class successfully                       | `scheduled_class_id`: 1        | `affectedRows`: 1                  | 200                 | Class confirmed successfully        |
| Confirm Class Not Found          | Should return 404 if class not found or already confirmed   | `scheduled_class_id`: 2        | `affectedRows`: 0                  | 404                 | No class found to confirm           |
| Confirm Class DB Error           | Should return 500 on database error                         | `scheduled_class_id`: 3        | `dbError`: Database connection error | 500                 | Failed to confirm class             |

---

### 3. Fetch Time Slots Test Cases

| **Test Case**                  | **Description**                                      | **Database Response**                                                          | **Expected Status** | **Expected Response**                                             |
|--------------------------------|------------------------------------------------------|-------------------------------------------------------------------------------|---------------------|------------------------------------------------------------------|
| Fetch All Time Slots           | Should fetch all time slots successfully             | `[{"timeslot_id": 1, "start_time": "09:00", "end_time": "10:00"}, {"timeslot_id": 2, "start_time": "10:00", "end_time": "11:00"}]` | 200                 | Same as dbResponse                                                |
| No Time Slots Found            | Should return 404 if no time slots found             | `[]`                                                                          | 404                 | No time slot found                                                |
| Fetch Time Slots DB Error      | Should return 500 on database error                  | `dbError`: Database connection error                                          | 500                 | Failed to fetch time slots                                        |

---

### 4. Fetch Scheduled Classes Test Cases

| **Test Case**                  | **Description**                                      | **Teacher ID**     | **Expected Result**                                                         |
|--------------------------------|------------------------------------------------------|---------------------|----------------------------------------------------------------------------|
| Fetch Scheduled Classes        | Should fetch scheduled classes successfully          | `teacherId`: 1     | `[{"scheduled_class_id": 1, "class_date": "2024-11-10", "status": "Confirmed", "course_code": "CS101", "course_title": "Introduction to Computer Science", "startTime": "09:00:00", "endTime": "10:30:00", "Room_no": "A101"}]` |
| No Classes Found               | Should return an empty array if no classes found     | `teacherId`: 999   | `[]`                                                                        |

| **Test Case**                  | **Description**                                      | **Initial Status**  | **Expected Affected Rows** |
|--------------------------------|------------------------------------------------------|----------------------|----------------------------|
| Update Status to Conducted     | Should update class status to "Conducted" if ended   | `initialStatus`: Confirmed | 3                          |
| No Class Matches Condition     | Should not update if no class matches the condition  | `initialStatus`: Conducted | 0                          |

---

### 5. Reschedule Class Test Cases

| **Test Case**                  | **Description**                                      | **Input**                                | **Expected Response**                            |
|--------------------------------|------------------------------------------------------|------------------------------------------|--------------------------------------------------|
| Valid Reschedule               | Should reschedule the class successfully             | `scheduled_class_id`: 1, `new_date`: "2024-11-15", `new_time_slot_id`: 2 | Status: 200, Message: Class rescheduled successfully |
| No Class Found                 | Should return 404 if no class found                  | `scheduled_class_id`: 999, `new_date`: "2024-11-20", `new_time_slot_id`: 3 | Status: 404, Message: No class found to confirm   |
| Reschedule DB Error            | Should return 500 on database error                  | `scheduled_class_id`: 2, `new_date`: "2024-11-10", `new_time_slot_id`: 1 | Status: 500, Message: Failed to reschedule class  |

---

### 6. Set Class Not Confirmed Test Cases

| **Test Case**                  | **Description**                                      | **Input**                      | **Database Response**               | **Expected Status** | **Expected Message**                |
|--------------------------------|------------------------------------------------------|--------------------------------|------------------------------------|---------------------|------------------------------------|
| Set Class Not Confirmed (Success) | Should set class status to "Scheduled" successfully | `scheduled_class_id`: 1        | `affectedRows`: 1                  | 200                 | Class status set to Scheduled       |
| Set Class Not Found            | Should return 404 if no class found to update        | `scheduled_class_id`: 2        | `affectedRows`: 0                  | 404                 | No class found to confirm           |
| Set Class DB Error             | Should return 500 on database error                  | `scheduled_class_id`: 3        | `dbError`: Database error          | 500                 | Failed to set class as not confirmed|

---