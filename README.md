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

Originally developed in Microsoft Visual Studio on Windows. During portfolio preparation, header filename capitalization was aligned for portable compilation, the displayed student ID was removed, and demo records were replaced with fictional samples. The program compiled and ran using g++ with C++17 on Linux; one signed/unsigned comparison warning remains.

```bash
g++ -std=c++17 -Wall main.cpp roster.cpp student.cpp -o roster_demo
./roster_demo
```

The original program's algorithms and control flow were preserved. This was a console smoke test, not comprehensive regression coverage.

The current README excludes university assessment directions. The current demo data no longer contains the author's student ID or personal email; older screenshots and Git history have not been scrubbed. The original coursework remains in repository history.

[Return to my developer portfolio](https://github.com/Nrobi71).
