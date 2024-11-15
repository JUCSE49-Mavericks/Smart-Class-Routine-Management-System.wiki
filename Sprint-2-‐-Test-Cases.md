# **Test Suite Documentation: Smart Class Routine Management System**

### **Project Name**: Smart Class Routine Management System  
**Project Overview**:  
The **Smart Class Routine Management System** is designed to help academic institutions efficiently manage and filter the syllabus data for various courses. It provides a user-friendly interface for faculty members and students to search and view course-related details like **course ID**, **course code**, **title**, **chapters**, and **learning outcomes**.

### **Modules**:
- **Filter Syllabus**: Allows users to search and filter the syllabus based on department, session, exam year, and course.

---

## **Test Suite: Filter Syllabus**

### **Module Description**:  
The **Filter Syllabus** module enables users to retrieve course details based on specific search criteria. This test suite ensures that the module works as expected across various input scenarios, including both valid and invalid inputs, and handles or fetches the requested syllabus data correctly.

---

| **Test Case ID** | **Test Objective**                                      | **Test Input**                                                           | **Expected Result**                                                              | **Actual Result**                                                                | **Status** |
|------------------|---------------------------------------------------------|-------------------------------------------------------------------------|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------|------------|
| **TC_001**       | **Verify** that **course data is fetched** successfully    | **Department**: Computer Science & Engineering <br><br> **Session**: 2019-2020 <br><br> **Exam Year**: 2024 <br><br> **Course**: Data Structures | **Course ID**: 4 <br><br> **Course Code**: CSE 101 <br><br> **Course Title**: Data Structures <br><br> **Chapters**: ["Introduction"] <br><br> **Objectives**: ["Understand Algorithms"] <br><br> **Prerequisites**: ["Basic Programming"] <br><br> **Recommended Books**: [{"Book Title": "Data Structures by Knuth"}] <br><br> **Student Learning Outcomes**: ["Problem Solving"] | **Course ID**: 4 <br><br> **Course Code**: CSE 101 <br><br> **Course Title**: Data Structures <br><br> **Chapters**: ["Introduction"] <br><br> **Objectives**: ["Understand Algorithms"] <br><br> **Prerequisites**: ["Basic Programming"] <br><br> **Recommended Books**: [{"Book Title": "Data Structures by Knuth"}] <br><br> **Student Learning Outcomes**: ["Problem Solving"] | **Passed** |
| **TC_002**       | **Verify** that an error is returned when the **department is not found** | **Department**: fsfs <br><br> **Session**: 2019-2020 <br><br> **Exam Year**: 2024 <br><br> **Course**: Data Structures | **Error**: Department not found | **Error**: Department not found | **Passed** |
| **TC_003**       | **Verify** that an error is returned **when the session is not found** | **Department**: Computer Science & Engineering <br><br> **Session**: 3dd <br><br> **Exam Year**: 2024 <br><br> **Course**: Data Structures | **Error**: Session not found | **Error**: Session not found | **Passed** |
| **TC_004**       | **Verify** that an error is returned when **the exam year is invalid** | **Department**: Computer Science & Engineering <br><br> **Session**: 2019-2020 <br><br> **Exam Year**: ffsd <br><br> **Course**: Data Structures | **Error**: Exam year not found | **Error**: Exam year not found | **Passed** |
| **TC_005**       | **Verify** that an error is returned when **the course is not found** | **Department**: Computer Science <br><br> **Session**: 2019-2020 <br><br> **Exam Year**: 2024 <br><br> **Course**: ddsd | **Error**: Course not found | **Error**: Course not found | **Passed** |
| **TC_006**       | **Verify** that an error is returned when **additional data fetch fails** | **Department**: Computer Science & Engineering <br><br> **Session**: 2019-2020 <br><br> **Exam Year**: 2024 <br><br> **Course**: Data Structures | **Error**: Failed to fetch chapters | **Error**: Failed to fetch chapters | **Passed** |
| **TC_007**       | **Verify** that multiple **chapters, objectives, and books are handled correctly** | **Department**: Computer Science & Engineering <br><br> **Session**: 2019-2020 <br><br> **Exam Year**: 2024 <br><br> **Course**: Algorithms <br><br> | **Course ID**: 5 <br><br> **Course Code**: CSE 102 <br><br> **Course Title**: Algorithms <br><br> **Chapters**: ["Sorting", "Searching", "Graphs"] <br><br> **Objectives**: ["Design algorithms", "Analyze complexity"] <br><br> **Prerequisites**: ["Data Structures"] <br><br> **Recommended Books**: [{"Book Title": "Introduction to Algorithms by Cormen"}, {"Book Title": "Algorithms by Sedgewick"}] <br><br> **Student Learning Outcomes**: ["Advanced Problem Solving", "Efficiency in Coding"] | **Course ID**: 5 <br><br> **Course Code**: CSE 102 <br><br> **Course Title**: Algorithms <br><br> **Chapters**: ["Sorting", "Searching", "Graphs"] <br><br> **Objectives**: ["Design algorithms", "Analyze complexity"] <br><br> **Prerequisites**: ["Data Structures"] <br><br> **Recommended Books**: [{"Book Title": "Introduction to Algorithms by Cormen"}, {"Book Title": "Algorithms by Sedgewick"}] <br><br> **Student Learning Outcomes**: ["Advanced Problem Solving", "Efficiency in Coding"] | **Passed** 
| **TC_008**       | **Verify** that empty **responses are returned for optional fields** | **Department**: Computer Science & Engineering <br><br> **Session**: 2019-2020 <br><br> **Exam Year**: 2024 <br><br> **Course**: Operating Systems <br><br> | **Course ID**: 6 <br><br> **Course Code**: CSE 201 <br><br> **Course Title**: Operating Systems <br><br> **Chapters**: ["Forking"] <br><br> **Objectives**: ["Analyze complexity"] <br><br> **Prerequisites**: [] <br><br> **Recommended Books**: [] <br><br> **Student Learning Outcomes**: ["Efficiency in Linux"] | **Course ID**: 6 <br><br> **Course Code**: CSE 201 <br><br> **Course Title**: Operating Systems <br><br> **Chapters**: ["Forking"] <br><br> **Objectives**: ["Analyze complexity"] <br><br> **Prerequisites**: [] <br><br> **Recommended Books**: [] <br><br> **Student Learning Outcomes**: ["Efficiency in Linux"] | **Passed** |

<p align="center">
<img src="images\TDD\TestCases\2.1.jpg" width="150%">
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