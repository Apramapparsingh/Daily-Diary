# Day 25 – Cybersecurity Training Diary

**Date:** 25/07/2026  
**Topic:** Multiple Port Scanning with Scan Time Calculation

## Objective
To improve the CyberShield TCP Port Scanner by using loops to scan multiple ports and adding a feature to calculate the total time taken to complete the scan.

## Tasks Performed

1. Continued developing the CyberShield TCP Port Scanner using Python.
2. Used a `for` loop to scan multiple ports within the range selected by the user.
3. Took the starting and ending port numbers as input from the user.
4. Used Python's `socket` library to check the status of each port.
5. Displayed whether each port was OPEN or CLOSED.
6. Added counters to calculate the total number of open and closed ports.
7. Used Python's `time` module to measure the scanning time.
8. Recorded the start time before scanning began.
9. Recorded the end time after scanning was completed.
10. Calculated the total scanning time by subtracting the start time from the end time.

## Commands and Code Concepts

- `import socket` – Imports the socket library for network communication.
- `import time` – Imports the time module.
- `for port in range(start_port, end_port + 1)` – Scans each port in the selected range.
- `time.time()` – Gets the current time in seconds.
- `start_time = time.time()` – Records the starting time.
- `end_time = time.time()` – Records the ending time.
- `scan_time = end_time - start_time` – Calculates the total scanning time.

## What I Learned

- How to use loops for scanning multiple ports.
- How to calculate the total number of open and closed ports.
- How to use Python's time module.
- How to calculate the execution time of a program.
- How to improve the performance and functionality of a port scanner.

## Conclusion

On Day 25, I added another important feature to my CyberShield TCP Port Scanner. The program can now scan multiple ports using a loop and calculate the total time required to complete the scanning process. It also displays the total number of open and closed ports. This made my project more informative and improved my understanding of Python programming and network scanning.
