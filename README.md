# Student Roster — C++

An object-oriented console application developed during my computer science degree to practice modeling and managing structured roster records.

## Functionality

- Parses comma-separated sample records
- Models students and their degree programs
- Adds, removes and prints roster entries
- Identifies malformed email addresses
- Calculates average course completion days
- Filters students by degree program

## Source layout

| File | Purpose |
| --- | --- |
| `main.cpp` | Program entry point and sample records |
| `student.h`, `student.cpp` | Student model and methods |
| `roster.h`, `roster.cpp` | Roster operations |
| `degree.h` | Degree-program enumeration |

Originally developed in Microsoft Visual Studio on Windows. Header file capitalization differs from the actual filenames, so a case-sensitive environment may need include paths adjusted before compilation. The original implementation has not been regression-tested during this portfolio update.

Historical sample data and course comments are being treated cautiously; the current README excludes university assessment directions. The original coursework remains in repository history.

[Return to my developer portfolio](https://github.com/Nrobi71).
