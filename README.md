Application Description 
My application is a student schedule manager that would be used by administrators at a school. It is designed to manage student information and class schedules. Users can add, view, update, and delete student records. These records will include name, gender, age, and grade. This application will also allow users to manage classes and assign students to different classes for different years. Purpose The purpose of the application is to make it easy for administrators to add students and their schedule to a database and store those records. It saves time and reduces errors compared to manual record keeping. This is a valuable application for a school that needs to track their students and their schedules. Output The application outputs data to the terminal which will include a list of students if they want to view and the ability to update the information through a menu based system. 
Data Storage 
The application will store data in a SQLLite database, which will include tables for students and classes. The students will have identifying information like age, name, gender, and grade. The classes will have class name, grade. There will also be a class detail table that will store the students in the class linked to a studentid and a classid as foreign keys. 
Design Description 
Class Definitions 
Student Class 
  Properties: 
    StudentID – int – unique identifier for each student 
    Name – string – the students name 
    Gender – string – the students gender 
    Age – int – the students age 
    Grade int – the students grade level 
  Methods: 
  AddStudent() – adds a student record 
  UpdateStudent() – updates student information 
  DeleteStudent() – deletes a student record 
  ViewStudent() – retrieves student information 
  toString() – overrides default method 
Class Class: 
  Properties: 
    ClassID – int – unique identifier for the class 
    ClassName – string – name of the class 
    GradeLevel – int – grade intended for the class 
  Methods: 
    AddClass() – adds a class 
    UpdateClass() – updates students in a class 
    DeleteClass() – deletes a class ListStudents() – lists the students in the class 
    ViewClasses() – lists the classes and information 
    ToString() – overrides default method 
    DropStudent() – drop a student from a class 
Data Storage 
  School Database 
    Student Table 
      StudentID (PK) – int – unique identifier for each student 
      Name – string – the students name 
      Gender – string – the students gender 
      Age – int – the students age 
      Grade int – the students grade level 
    Class Table 
      ClassID (PK) – int – unique identifier for the class 
      ClassName – string – name of the class 
      GradeLevel – int – grade intended for the class 
   
