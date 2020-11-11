# App03: Student Grades
## Description
The applications is used to calculate the final mark and grade for a student who has completed four modules as part of their course.  To complete a module the students must be awarded a mark of 40% or more.

In this first version of the App you can assume that their will only ever be four modules, and no final grade can calculated unless the student has completed four modules.  Each module completed gains the student 15 credits towards completing their course.
You can use an ArrayList to store 4 modules if you understand that concept, or you can simple have four attributes in a Course, one for each of the modules.
## Requirements
The application must have the following features
1. It can create a Student object.
2. It can create a Course object.
3. A student can be enrolled on a course.
4. It can create a Module with a title, a module code and a percentage mark.
5. A percentage mark can be awarded to a module
5. A course must contain four modules.
6. Module details can be printed.
7. Four modules can be added to a course.
8. The details of the course and its modules can be printed
9. A final grade can be calculated for a course consisting of 4 modules.
10. The final grade and the marks for the four modules can be printed out for a student

Marks are always whole numbers and they can be converted into grades using the following conversion table:-
* Marks 0 - 39   = F
* Marks 40 - 49  = D
* Marks 50 - 59  = C
* Marks 60 - 69  = B
* Marks 70 - 100 = A
## Design
![Class Diagram](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Student%20Grades/Classes.png)
![Course Class](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Student%20Grades/Course1.png)
![Course Class](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Student%20Grades/Course2.png)
![Course Class](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Student%20Grades/Cours3.png)
![Grades Class](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Student%20Grades/Grades.png)
![Module Class](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/images/Student%20Grades/Module.png)
## Testing
![Testing of StudentGrades](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/studentGrades/studentGradesLog)
![Final Mark Testing](https://github.com/kat-3/Charlie-O-Sullivan-BlueJ-Apps/blob/master/studentGrades/MarkTesting)
## Evaluation
A student is able to be created, enrolled on to a course and can have marks printed off.
There is no way for a student to have their own individual marks.
A course can be created, and with modules attatched.
Individual Modules can be created, with marks, IDs and titles.
Final grades can be calculated from a mark percentage with an enumeration value.