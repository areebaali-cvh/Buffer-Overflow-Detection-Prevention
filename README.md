# Buffer Overflow Detection & Prevention System

**Semester Project**  
**Author: ARIBA**

## Overview
This academic project demonstrates buffer-overflow detection and prevention concepts through a Windows C++ GUI and a 32-bit MASM assembly simulation.

## Features
- Input validation and protected buffer-copy logic
- Controlled unsafe-mode demonstration in a simulated memory frame
- Canary and return-address marker monitoring
- Security status and risk reporting in the GUI
- Interactive assembly demonstration and automated test suite
- Screenshots documenting the recorded project runs

## Technology
- C++ / Win32 GUI
- MASM 32-bit (`ml.exe`)
- Irvine32 library
- Visual Studio on Windows (x86/Win32 configuration for MASM)

## Repository contents
- `BufferOverflowGUI/` — Windows GUI source and Visual Studio project
- `Buffer_Overflow_Project/` — MASM source, project file, and Irvine32 support files
- `screenshots/` — project execution evidence
- `test-results/test_results.txt` — recorded test output
- `DOCUMENTATION.md` and `DETAILED_PROJECT_DOCUMENTATION.md` — project explanation
- `INSTALLATION_AND_SETUP_GUIDE.md` — setup and run instructions
- `AUTHORS.md` — author and typed signature
- `LICENSE` — MIT license for original project materials

## Test record
The included test log records **7 passed / 0 failed** for the MASM automated suite. This is the supplied run record; results may vary if the project is rebuilt or modified.

## Important scope note
The unsafe demonstration operates on a simulated byte-array frame. It does not overwrite the operating system's real stack, change a real return address, or execute an exploit. The included GUI visualizes input validation and buffer-safety decisions.

## Setup
See [Installation & Setup Guide](INSTALLATION_AND_SETUP_GUIDE.md).
