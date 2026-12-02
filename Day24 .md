# Day 24 – Cybersecurity Training Diary

**Date:** 24/07/2026  
**Topic:** Multiple TCP Port Scanning Using Python

## Objective
To improve the CyberShield TCP Port Scanner by scanning multiple ports within a range selected by the user and displaying the total number of open and closed ports.

## Tasks Performed

1. Continued working on the CyberShield TCP Port Scanner project.
2. Improved the Python program to scan multiple TCP ports instead of scanning only one port.
3. Added an option for the user to enter the starting and ending port numbers.
4. Used Python's `socket` library to establish connections with the selected ports.
5. Used the `connect_ex()` function to check the status of each port.
6. Displayed the status of each scanned port as OPEN or CLOSED.
7. Added counters to calculate the total number of open and closed ports.
8. Displayed the final scanning summary in the terminal.

## Commands and Code Concepts

- `import socket` – Imports the socket library.
- `socket.socket()` – Creates a TCP socket.
- `settimeout()` – Sets the maximum time to wait for a connection attempt.
- `connect_ex()` – Attempts to connect to a particular port.
- `range(start_port, end_port + 1)` – Iterates through the selected port range.
- `open_ports` – Counts the open ports.
- `closed_ports` – Counts the closed ports.

## What I Learned

- How to scan multiple ports using Python.
- How to take a port range as input from the user.
- How to use loops in a port-scanning program.
- How to identify open and closed ports.
- How to count and display scanning results.
- How to improve the functionality of a basic port scanner.

## Conclusion

On Day 24, I improved my CyberShield TCP Port Scanner by adding multiple-port scanning functionality. Now, users can select a port range, and the program checks each port and displays its status. At the end, it shows the total number of open and closed ports. This was an important step towards developing a more useful and functional port-scanning tool.
