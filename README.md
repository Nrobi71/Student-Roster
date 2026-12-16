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

Originally developed in Microsoft Visual Studio on Windows. During portfolio preparation, header filename capitalization was aligned for portable compilation, demo records were replaced with fictional samples. The program compiled and ran using g++ with C++17 on Linux; one signed/unsigned comparison warning remains.

```bash
g++ -std=c++17 -Wall main.cpp roster.cpp student.cpp -o roster_demo
./roster_demo
```

The original program's algorithms and control flow were preserved. This was a console smoke test, not comprehensive regression coverage.

The current demo uses fictional records, and the portfolio overview describes the application rather than reproducing assessment directions. The original coursework remains in repository history.

[Return to my developer portfolio](https://github.com/Nrobi71).
