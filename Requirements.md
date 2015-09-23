## Requirements

### Roles

There are two roles in our application
* Professors
* Students

#### Professors

Professors have following attributes

* Name

Professors can do following actions

* Create
* Mark Attendance
* Activate 

###### Create
Professors can create classrooms. 

###### Mark Attendance
If a student can't use our system, professor can manually mark his attendance to the classroom directly using the application

###### Activate
Professors will have an option to activate the application any time during the class and deactivate in 10-15 min, so that students can mark their attendance only during this period of time.

#### Students

Students have following attributes

* Name

Students can do the following actions

* Register
* Record
* Attendance

###### Register
Students can register for the classrooms created by the professors

###### Record
Students can use the application to record their voice sample

###### Attendance
Students can use the application to mark their attendance towards a classroom

### Entities

There are following entities in our application

* Classrooms

#### Classrooms

Classrooms consists of following attributes
* Location
* Dates
* Start Time and End Time
* Students
* Professor
* Attendance record

###### Location
Location will be the GPS coordinates of the classroom

###### Dates
Dates will be all the dates, the class is scheduled to take place

###### Start and End Time
Duration of the class

###### Students
All the students who registered for the class

###### Professor
Professor who created the class

###### Attendance Record
Attendance record of each student in the class
