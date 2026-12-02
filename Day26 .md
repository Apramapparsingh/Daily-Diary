# Day 26 – Cybersecurity Training Diary

**Date:** 26/07/2026  
**Topic:** Identifying Service Names of Open Ports

## Objective
To improve the CyberShield TCP Port Scanner by adding a feature that identifies and displays the common service name associated with an open port.

## Tasks Performed

1. Continued working on the CyberShield TCP Port Scanner project.
2. Improved the existing multiple-port scanning functionality.
3. Used Python's `socket` library to check whether a port is open or closed.
4. Added a new feature to identify the common service name associated with an open port.
5. Used the `socket.getservbyport()` function to retrieve the standard service name for a port number.
6. Displayed the port number along with its service name when the port was open.
7. For example, if port 80 was open, the program displayed its commonly associated service name as HTTP.
8. Added an `Unknown` message for port numbers whose service name was not available in the system's service database.
9. Tested the updated program to check whether the new feature was working correctly.

## Commands and Code Concepts

- `import socket` – Imports the socket library.
- `socket.getservbyport(port, 'tcp')` – Retrieves the standard service name associated with a TCP port number.
- `try` and `except` – Handle cases where a service name cannot be found.
- `print()` – Displays the port number and its associated service name.

**Example Output:**

```text
[+] Port 22 OPEN (SSH)
[+] Port 80 OPEN (HTTP)
[+] Port 443 OPEN (HTTPS)
[-] Port 25 CLOSED
```

## What I Learned

- How port numbers are associated with network services.
- How to identify common service names using Python.
- How to use the `socket.getservbyport()` function.
- How to handle unknown service names using exception handling.
- How to make the CyberShield scanner more informative and user-friendly.

## Conclusion

On Day 26, I added a new feature to my CyberShield TCP Port Scanner that displays the common service name associated with an open port. For example, when port 80 is found open, the program displays HTTP along with the port number. This improvement made the scanning results easier to understand and helped me learn more about network ports and their associated services.
