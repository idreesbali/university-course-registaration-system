# University Course Registration System

A menu-driven console application written in C that lets a student register for courses, drop courses and view a weekly timetable. It checks seat availability and time clashes automatically, and stores each student's data in a text file.

## Features

- Student login with name and student ID (the ID format is validated)
- New students choose their semester (1-8); returning students are recognised and their registered courses are loaded from their file
- View the available courses of your semester: code, title, credit hours, seats, days and time
- Register for up to 5 courses
- Automatic checks on every registration: course exists, not already registered, seat available, no time clash
- Drop a registered course
- Weekly timetable (Monday to Friday, 08:00 to 17:00) for the registered courses
- Course data and student records are stored in plain text files, so no database is needed

## Technologies Used

- C language (standard library only)
- Structures and arrays
- File handling (text files)
- Modular programming: four `.c` files and one shared header

## How to Run

You need a C compiler such as GCC.

Compile:

```
gcc main.c courses.c registration.c timetable.c -o portal
```

Run:

```
./portal
```

On Windows, run `portal.exe` instead.

Run the program from inside the project folder, because it reads the semester files from the current folder.

## How to Use

**Student ID format:** `YYK-NNNN`, where `YY` is the batch (23 to 26), followed by `K`, a hyphen and four digits. Example: `25K-1234`. The name and ID are saved in capital letters.

**Menu options:**

```
[1] Display Available Courses
[2] Register a New Course      (type course codes one by one, 0 returns to the menu)
[3] View Personal Timetable
[4] Drop a Course
[5] Exit Portal
```

## Registration Rules

A course is registered only if all of these are true:

1. The student has fewer than 5 registered courses.
2. The course code exists in the student's semester.
3. The course is not already registered.
4. Seats are available in the course.
5. The course does not clash with a registered course.

Two courses clash when they meet on at least one common day and their times overlap. Example: ICT102 (Tue, Thu 10:30-12:00) and OOP103 (Tue 11:00-13:00) clash on Tuesday. Back-to-back classes, where one ends exactly when the other starts, do not clash.

## Sample Run

Registering courses for a semester 2 student:

```
Enter Course Code (0 to exit): OOP102
Course registered successfully!

Enter Course Code (0 to exit): ICT102
Course registered successfully!

Enter Course Code (0 to exit): OOP103
Clash! OOP103 overlaps with ICT102, which you already registered.
```

Timetable of the two registered courses:

```
===================== TIMETABLE =====================
Time        Mon      Tue      Wed      Thu      Fri
08:00-09:00 OOP102   --       OOP102   --       OOP102
09:00-10:00 OOP102   --       OOP102   --       OOP102
10:00-11:00 --       ICT102   --       ICT102   --
11:00-12:00 --       ICT102   --       ICT102   --
12:00-13:00 --       --       --       --       --
13:00-14:00 --       --       --       --       --
14:00-15:00 --       --       --       --       --
15:00-16:00 --       --       --       --       --
16:00-17:00 --       --       --       --       --
```

## Project Structure

```
main.c                  Entry point: input validation, login, menu loop
common.h                Course structure, constants and function declarations
courses.c               Loading, searching and displaying the course catalog
registration.c          Student files, register and drop, clash checking
timetable.c             Weekly timetable display
semester1courses.txt    Course catalog of semester 1
...
semester8courses.txt    Course catalog of semester 8
```

## Data Files

**Course catalog** (`semester1courses.txt` to `semester8courses.txt`), one course per line:

```
CODE|Title|Credits|Seats|Mon|Tue|Wed|Thu|Fri|StartHH|StartMM|EndHH|EndMM
PF101|Programming Fundamentals|3|40|1|0|1|0|1|08|00|09|30
```

The `Mon` to `Fri` fields are `1` if the class meets on that day and `0` if it does not. Each file holds up to 10 courses. To add or change a course, edit the file; no recompiling is needed.

**Student record** (`NAME_ID.txt`): the first line is `NAME|ID|SEMESTER`, followed by one registered course code per line.

```
AYESHA KHAN|25K-1234|2
OOP102
ICT102
```

## Limitations

- Seat counts are kept in memory only, so they reset to the catalog values each time the program starts.
- A student can hold at most 5 courses, and a semester file can hold at most 10 courses.
- There is no password; the name and ID together identify a student.
- The menu expects numeric input.

## Authors

- Muhammad Hussain
- Idrees
