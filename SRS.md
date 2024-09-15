<div align="center">

### ![JU Logo](images/SRS/JU_Logo.png)

## Jahangirnagar University

### SMART CLASS ROUTINE MANAGEMENT SYSTEM

---

### Submitted To:

**DR. MD. MUSFIQUE ANWAR**  
Professor  
Department of Computer Science and Engineering  
Jahangirnagar University  

**DR. MD. HUMAYUN KABIR**  
Professor  
Department of Computer Science and Engineering  
Jahangirnagar University  

---

### Submitted By:

<table>
    <tr>
        <th>Full Name</th>
        <th>Roll No.</th>
    </tr>
    <tr>
        <td>SADIA HOSSAIN</td>
        <td>347</td>
    </tr>
    <tr>
        <td>UMMA SUMAIYA JAHAN</td>
        <td>351</td>
    </tr>
    <tr>
        <td>JANNATI TAJRIMIN MITU</td>
        <td>358</td>
    </tr>
    <tr>
        <td>TRISHA SARKAR</td>
        <td>359</td>
    </tr>
    <tr>
        <td>AKILA NIPO</td>
        <td>368</td>
    </tr>
    <tr>
        <td>RUBAYED ALL ISLAM</td>
        <td>370</td>
    </tr>
</table>

---

Department of Computer Science and Engineering  
Jahangirnagar University  
Savar, Dhaka, Bangladesh


---

</div>




# 4.Constraints

## 4.1 Technical Constraints
- **System Scalability:** The system needs to handle up to 500 simultaneous active users during peak usage times.
<!-- - **Memory Requirements:** The system requires approximately 10-15 GB of initial database storage for superusers, with an estimated growth of 1-2 GB per academic session. -->


## 4.2 Performance Constraints
- Routines should be generated within 2 seconds after uploading relevant files.
- The interface must load within 2-3 seconds, especially for data-heavy screens like schedule views and syllabus files.

## 4.3 Time Constraints

- **Real-Time Updates:** Schedule changes must be reflected in the system within 2-3 seconds of modification.

- **Development Phases:**
  - **Feature Implementation Deadlines:** Core features such as routine generation, file uploads, and academic data management must be completed within 2-3 months.
  - **Testing and Deployment:** A testing window of 3-5 weeks is needed to ensure that routines are generated correctly without overlaps or scheduling conflicts, directly impacting launch readiness.

## 4.4 Budget Constraints
- Allocation of resources for development (proficiency in Node.js, SQL, ReactJS, and database optimization techniques), cloud hosting, and maintenance efforts.

## 4.5 Regulatory and Compliance Constraints

- **Data Protection Requirements:**
  - **Data Privacy Regulations:** The system must comply with data protection laws to ensure the secure handling of personal information.
  - **Security Standards:** The system must comply with security standards to protect against data breaches, unauthorized access, and other cybersecurity threats.

## 4.6 Resource Constraints
- **Server Capacity:** The system requires dedicated servers with at least 8 GB RAM (for system administrators) to handle routine generation algorithms and multiple concurrent database transactions efficiently.

## 4.7 User Experience Constraints
- **Training and Onboarding:** A minimum of 5 hours of training per user role (Super User, Teacher) is required to ensure effective use of the system.


---


# 6. Risk Definitions

## 6.1 Technical Risks
Challenges related to system scalability may lead to performance degradation, especially during peak times.

## 6.2 Data Security Risks
Handling sensitive data like teacher and student information poses risks related to data breaches and unauthorized access.

## 6.3 Regulatory Risks
Non-compliance with data privacy laws and security standards can result in legal consequences and damage the institution's reputation.

## 6.4 Performance Risks
Delays in routine generation or slow interface response times could impact user experience, leading to dissatisfaction among super users and teachers.

## 6.5 Time Risks
Tight development schedules with set deadlines for core features and testing phases could lead to rushed implementations, increasing the chances of bugs and system failures.

## 6.6 Resource Risks
Limited availability of skilled developers and infrastructure resources could constrain the project’s ability to meet performance and scalability requirements.

Understanding these risks is essential to implementing mitigation strategies, such as rigorous testing, regular backups, and ensuring compliance with security standards to safeguard the project’s success.



## 10.1 User Story: Generate Routine

### As a superuser, I want to generate a routine for a department so that the department’s classes can be scheduled efficiently, accounting for teacher preferences, available time slots, and room availability.

### Confirmation:

#### **Success:**

##### Selecting a Department:
- The user selects a department from a dropdown menu listing all available departments.

##### Defining the Number of Slots:
- The user inputs the number of daily class slots (e.g., 4 or 5) for the selected department.

##### Defining Slot Duration:
- The user selects the duration of each class slot for that department from a number of available options.

##### Selecting Start and End Time of the Day:
- The user specifies the start and end times for the class day of that department (e.g., 9 AM to 5 PM).

##### Defining the Duration and Time of Lunch Break:
- The user selects the duration and the specific time when the lunch break will occur, based on the already defined class slots and duration.

##### Specifying the Class Counts per Week:
- From a list of all courses in the department, the user specifies how many classes each course will have per week (e.g., theory classes twice a week, lab classes once a week).

##### Defining the Duration of Specific Classes:
- The user will have the option to specify the duration of each course.
- If any course requires more than one class slot (e.g., a lab class that takes up two theory slots), the user specifies the number of regular slots required for that course.

##### Selecting Number of ‘Regular Classrooms’ Available in the Department:
- The user selects the number of regular classrooms available in the department.

##### Selecting Specialized Classroom Categories and Keeping their Counts:
- The user selects the category of specialized classrooms available in the department (e.g., ‘Circuit Lab’, ‘Computer Lab’).
  - For each category, an option appears for selecting the name of that category and specifying the number of rooms available in the department for that category.
  - *(i.e., In Dept. of CSE, Jahangirnagar University, there are 2 categories of dedicated rooms: Computer Lab (3 rooms), Circuit Lab (1 room))*

##### Specifying Courses according to Dedicated Rooms:
- The user specifies the type of room needed for each course by choosing between ‘regular’ and ‘specialized’ rooms.
  - Specialized rooms are further classified (e.g., circuit labs for circuit classes, computer labs for programming or networking courses) according to the available specialized rooms in that department.

##### Viewing and Selecting Teacher Preferences:
- The system displays a list of all teachers in the selected department.
- The user also selects the preferred time slots for each teacher.
  - The system dynamically offers time slot options based on the previously defined number of slots, class durations, and start/end times.

##### Generating the Routine:
- The user clicks "Generate Routine." The system processes all the inputs, creates the class schedule, and displays it for review.

---


### **Failure:**

#### Department Selection Failure:
- **Message**: "Department selection failed. Please try again."

#### Number of Slots Not Defined:
- **Message**: "Number of class slots is missing. Please define the number of slots to proceed."

#### Slot Duration and Break Time Not Defined:
- **Message**: "Class duration or break time not specified. Please provide the duration for each slot and the break time."

#### Start and End Time Not Specified:
- **Message**: "Start and end times of the day are missing. Please set the working hours to proceed."

#### Lunch Break Not Scheduled:
- **Message**: "Lunch break time not provided. Please specify when the break will occur."

#### Class Count Not Specified for Courses:
- **Message**: "Class count per week is not specified for one or more courses. Please review and provide the necessary input."

#### Class Duration for Specific Courses Not Defined:
- **Message**: "Combined slot duration for a specific course is not provided. Please select how many slots the class will take."

#### Regular Classroom Count Not Selected:
- **Message**: "Number of regular classrooms available in the department is not selected."

#### Specialized Classroom Category Not Selected:
- **Message**: "Category of specialized classroom not selected. Please select the type and number of specialized rooms."

#### Room Type Not Specified for Courses:
- **Message**: "Room type for one or more courses is missing. Please specify if the course requires a regular or specialized room."

#### Teacher Preferences Not Recorded:
- **Message**: "Teacher preferences for time slots or days are incomplete. Please select preferred times and days for each teacher."

#### Routine Generation Failure:
- **Message**: "Failed to generate the routine due to incomplete or conflicting inputs. Please review the inputs and try again."

---

## 10.2 User Story: Filter Syllabus (Teacher)

### As a teacher, I want to fetch the syllabus for the courses I teach so that I can easily access and review the course details, including learning objectives, chapters, and other criteria.

### Confirmation:

#### **Success:**

##### Redirecting to the Syllabus Filtering Interface:
- Upon logging in, the teacher can redirect to the syllabus filtering interface from the navigation bar.

##### Session and Course Retrieval:
- Based on the teacher's login information, the system automatically retrieves their associated department and presents a list of available sessions and courses for selection.

##### Selecting the Session (Batch):
- The teacher selects the session or batch (e.g., 2019-2020) from the list provided.
  - The system then displays the available courses for that session.

##### Selecting Single or Multiple Courses:
- The teacher is presented with a list of courses relevant to the selected session.
  - He/She can select either a single course or multiple courses (e.g., "CSE 403", "CSE 404") from the list.

##### Selecting Syllabus Portions to View:
- After selecting the courses, the teacher is given the option to filter specific portions of the syllabus. Options include:
  - Student Learning Outcomes
  - Recommended Books
  - Chapters
  - Course Credit
  - Contact Hours
  - Course Title
- The teacher selects one or multiple portions they want to view.

##### Fetching the Syllabus:
- After making the necessary selections, the teacher clicks the "Fetch Syllabus" button.
  - The system retrieves and displays the syllabus based on the selected courses and portions in either a consolidated or separate view.

##### Displaying the Filtered Syllabus:
- The filtered syllabus appears on the screen, showing all the requested details, either for multiple courses or separately for each course.
  - The teacher can view each course’s learning objectives, chapters, required readings, contact hours, and more.

##### Downloading the Syllabus:
- The teacher is given the option to download the syllabus for the selected courses.
  - The system provides an option to download either separate files for each course or a merged document containing the syllabus for all selected courses.

---


### **Failure -**

1. **Redirect Failure:**
   - **Message:** "Unable to redirect to the syllabus filtering interface. Please try again later."

   <br>

2. **Session Selection Error:**
   - **Message:** "No sessions found for your department. Please verify your session or contact the administrator."

   <br>

3. **Course Selection Failure:**
   - **Message:** "No courses available for the selected session. Please check your session or contact the administrator."

   <br>

4. **Syllabus Portion Selection Error:**
   - **Message:** "You must select at least one portion of the syllabus to proceed."

   <br>

5. **Syllabus Fetch Failure:**
   - **Message:** "Failed to retrieve syllabus. Please check your selection and try again."

   <br>

6. **Display Failure:**
   - **Message:** "Unable to display the syllabus. Please try again later."

   <br>

7. **Download Failure:**
   - **Message:** "Failed to download the syllabus. Please try again later."

   <br>

---

## 10.3 User Story: Filter Syllabus (Teacher)

**As a student, I want to view and download the syllabus for my academic year so that I can easily access the course details, learning objectives, and required chapters for all courses in that year.**

#### **Confirmation:**

#### **Success -**

1. **Redirecting to the Syllabus Filtering Interface:**
   - Upon logging in, the student can redirect to the syllabus filtering interface from the navigation bar.

   <br>

2. **Academic Year and Course Retrieval:**
   - Based on the student’s login information, the system automatically retrieves their academic year (e.g., 1st Year, 2nd Year, etc.) and presents a list of all courses associated with that year for selection.

   <br>

3. **Selecting Single or Multiple Courses:**
   - The student is shown a list of courses relevant to their academic year.
   - They can select either a single course or multiple courses to view the syllabus (e.g., "CSE 403", "CSE 404").

   <br>

4. **Selecting Syllabus Portions to View:**
   - After selecting the courses, the student has the option to filter specific parts of the syllabus they wish to view, including:
     - Student Learning Outcomes
     - Recommended Books
     - Chapters
     - Course Credit
     - Contact Hours
     - Course Title
   - The student selects one or multiple portions they want to review.

   <br>

5. **Fetching the Syllabus:**
   - After making the selections, the student clicks the "Fetch Syllabus" button.
   - The system retrieves and displays the syllabus for the selected courses and portions in either a consolidated or separate view.

   <br>

6. **Displaying the Filtered Syllabus:**
   - The filtered syllabus appears on the screen, showing all the requested details for the selected courses.
   - The student can view information like learning objectives, chapters, required readings, contact hours, and more, either for multiple courses or separately for each course.

   <br>

7. **Downloading the Syllabus:**
   - The student is given the option to download the syllabus for the selected courses.
   - They can download either separate files for each course or a merged document containing the syllabus for all the selected courses.

   <br>

#### **Failure -**

1. **Redirect Failure:**
   - **Message:** "Unable to redirect to the syllabus filtering interface. Please try again later."

   <br>

2. **Academic Year Retrieval Error:**
   - **Message:** "Failed to retrieve your academic year details. Please log in again or contact the administrator."

   <br>

3. **Course Selection Failure:**
   - **Message:** "No courses available for the selected academic year. Please verify your year or contact the administrator."

   <br>

4. **Syllabus Portion Selection Error:**
   - **Message:** "You must select at least one portion of the syllabus to proceed."

   <br>

5. **Syllabus Fetch Failure:**
   - **Message:** "Failed to retrieve syllabus. Please check your selection and try again."

   <br>

6. **Display Failure:**
   - **Message:** "Unable to display the syllabus. Please try again later."

   <br>

7. **Download Failure:**
   - **Message:** "Failed to download the syllabus. Please try again later."

   <br>