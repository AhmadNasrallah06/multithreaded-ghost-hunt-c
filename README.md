# Multithreaded Ghost Hunt Simulation

A C systems-programming project developed for COMP 2401 at Carleton University. The program simulates hunters investigating a building to collect evidence and identify a ghost, using either sequential turns or concurrent POSIX threads.

## Features
- Binary building and crew file loading
- Dynamically allocated rooms and hunter collections
- Ghost and hunter behavior, navigation, and evidence collection
- Device checkout and shared case-board updates
- Sequential and multithreaded simulation modes
- Mutex-protected shared resources
- Live action display and event recording
- Automated building-loader and simulation validation

## Technologies
C17, POSIX threads (pthreads), mutexes, dynamic memory management, binary file I/O, Make, Linux.

## Build and run
On Linux with a C compiler and Make:

```bash
make
./hunt data/tanglewood.bldg data/society.crew --seed 1 --fear 1000
./hunt data/tanglewood.bldg data/society.crew --seed 1 --fear 1000 --threaded
```

Add `--show` for a live action display or `--watch` for recorded events.

## Tests

```bash
make test-bldg
make tester
./hunt data/tanglewood.bldg data/society.crew --seed 1 --fear 1000
./tester data/tanglewood.bldg
./hunt data/tanglewood.bldg data/society.crew --seed 1 --fear 1000 --threaded
./tester data/tanglewood.bldg --threaded
make clean
```

The building-loader tests and simulation tester passed in both sequential and threaded modes in a local Linux test run.

## My contributions — Ahmad Nasrallah
- Implemented ghost and hunter turn logic.
- Implemented hunter trail retracing, device checkout, and evidence reporting.
- Validated behavior using the simulation tester.
- Collaborated on threaded mode, code review, and final verification.

## Credits
Group project by Ahmad Nasrallah and Mahdi Fares. Mahdi implemented the binary building and crew loaders, room connections, and memory cleanup, and ran building and Valgrind tests. Both contributors worked on threaded mode. The COMP 2401 course starter supplied original tools, test programs, sample data, and project scaffolding.

Published as a portfolio project with permission from the instructor and project collaborator.
