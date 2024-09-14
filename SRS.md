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

</div>

## User Story: Generate Routine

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