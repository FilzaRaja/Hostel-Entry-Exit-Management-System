# Hostel Entry and Exit Management System

A C++ console-based hostel management project developed for a third-semester Data Structures and Algorithms course. It demonstrates linked lists, queues, a stack, vectors, Quick Sort, and file handling in a hostel administration scenario.

## Project overview

The menu-driven application covers hostel resident registration and login, day scholar registration and lookup, entry/exit tracking, laundry requests, complaint registration, and administrative views.

## Features in the supplied source

- Resident registration and login.
- Day scholar registration and lookup.
- Hostel entry and exit count tracking.
- Laundry requests with a calculated collection date.
- Complaint registration and text-file logging.
- Admin views for laundry requests, complaints, and resident/day scholar status.
- CSV-based resident and day scholar records.

## Data structures and algorithms

| Concept | Implementation |
|---|---|
| Linked lists | `list<User>` and `list<DayScholar>` |
| Queues | Laundry requests and per-user complaints |
| Stack | User entry/exit operation records |
| Vectors | Temporary collections used for sorting |
| Quick Sort | Sorts residents by ID and day scholars by roll number |
| File handling | CSV records and complaint text file |

## Build and run

Requires a C++ compiler with C++11 support or later.

```bash
g++ -std=c++11 -Wall -Wextra main.cpp -o hostel-management
./hostel-management
```

On Windows, run `hostel-management.exe` from PowerShell or Command Prompt.

The application uses local files such as `users.csv`, `day_scholars.csv`, and `complaint.txt` in its working directory.

## Repository contents

- `main.cpp` — C++ source code.
- `docs/Project-Documentation.pdf` — full project documentation with architecture diagrams and workflow flowcharts.
- `docs/PROJECT-NOTES.md` — scope and accuracy notes.
- `screenshots/` — add genuine screenshots from a locally running application.
- `.gitignore` — excludes generated binaries and runtime data.

## Academic context

- **Course:** Data Structures and Algorithms
- **Semester:** Third
- **Project type:** Group project
- **Contributors:** Filza Raja, Menal Shahid, Malaika Minhas, and Tayyaba Munir

## Limitations and accuracy notes

This is an academic console application, not a production-ready hostel security or authentication system.

- The original source contained a hardcoded demonstration administrator username and password. The repository copy replaces these literals with `CHANGE_ME` placeholders. Set local test values before using admin functions; never use real credentials.
- User passwords are stored as plain text in CSV. This is not secure password storage.
- Some update paths use `lines.back()` rather than the index of the matching record, which can overwrite the wrong row.
- CSV records are not fully loaded into in-memory linked lists at startup.
- Viewing laundry requests and complaints removes items from their in-memory queues.
- Input validation, unique ID generation, and persistence need improvement.

The original proposal describes a website authentication system with password encryption and account recovery. Those capabilities are not demonstrated by the supplied C++ source, so they are not claimed here.

See [`docs/Project-Documentation.pdf`](docs/Project-Documentation.pdf) for the detailed project report, flowcharts, DSA explanation, limitations and future roadmap.
