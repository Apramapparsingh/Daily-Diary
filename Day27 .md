# Day 27 – Cybersecurity Training Diary

**Date:** 27/07/2026  
**Topic:** Completion of CyberShield v1.0 – TCP Port Scanner

## Objective

To complete the CyberShield TCP Port Scanner by combining all the developed features, testing the program, and displaying the final scanning results.

## Tasks Performed

1. Successfully completed the CyberShield v1.0 – TCP Port Scanner project.
2. Combined all the previously developed features into one Python program.
3. Added user input to select the target IP address and port range.
4. Used a loop to scan multiple TCP ports.
5. Used the Python `socket` library to identify open and closed ports.
6. Added service name identification for open ports, such as HTTP, SSH, and HTTPS.
7. Added counters to calculate the total number of open and closed ports.
8. Used the Python `time` module to calculate the total scanning time.
9. Added functionality to save scanning results in a text file named `scan_results.txt`.
10. Tested the complete program and checked its output.

## Complete Project Code

**File name: `main.py`**

```python
import socket
import time

print("=" * 45)
print("       CyberShield v1.0")
print("         TCP Port Scanner")
print("=" * 45)

target = input("Enter Target IP Address: ")

try:
    start_port = int(input("Enter Starting Port: "))
    end_port = int(input("Enter Ending Port: "))

    if not (1 <= start_port <= 65535 and
            1 <= end_port <= 65535):
        print("Invalid port range!")
        exit()

    if start_port > end_port:
        print("Starting port must be smaller!")
        exit()

    open_ports = 0
    closed_ports = 0

    start_time = time.time()

    with open("scan_results.txt", "w") as file:
        file.write("CyberShield v1.0 Scan Results\n")
        file.write(f"Target: {target}\n")
        file.write(
            f"Port Range: {start_port}-{end_port}\n"
        )
        file.write("-" * 40 + "\n")

        for port in range(start_port, end_port + 1):
            sock = socket.socket(
                socket.AF_INET, socket.SOCK_STREAM
            )
            sock.settimeout(1)

            result = sock.connect_ex((target, port))

            if result == 0:
                try:
                    service = socket.getservbyport(
                        port, "tcp"
                    )
                except OSError:
                    service = "Unknown"

                message = (
                    f"[+] Port {port} OPEN ({service})"
                )
                print(message)
                file.write(message + "\n")
                open_ports += 1

            else:
                message = f"[-] Port {port} CLOSED"
                print(message)
                file.write(message + "\n")
                closed_ports += 1

            sock.close()

        end_time = time.time()
        scan_time = end_time - start_time

        total_ports = open_ports + closed_ports

        print("\n========== SCAN SUMMARY ==========")
        print("Total Ports Scanned:", total_ports)
        print("Open Ports:", open_ports)
        print("Closed Ports:", closed_ports)
        print("Scan Time:", round(scan_time, 2), "seconds")

        file.write("\n========== SCAN SUMMARY ==========\n")
        file.write(f"Total Ports Scanned: {total_ports}\n")
        file.write(f"Open Ports: {open_ports}\n")
        file.write(f"Closed Ports: {closed_ports}\n")
        file.write(f"Scan Time: {scan_time:.2f} seconds\n")

    print("\nScan report saved as scan_results.txt")

except ValueError:
    print("Please enter valid port numbers.")

except KeyboardInterrupt:
    print("\nScan interrupted by user.")

except socket.gaierror:
    print("Invalid target address or hostname.")

except OSError as error:
    print("Network error:", error)
```

## Sample Output

*Example result for testing on a local computer (127.0.0.1). Actual results will depend on the target system and running services.*

```text
=============================================
       CyberShield v1.0
         TCP Port Scanner
=============================================

Enter Target IP Address: 127.0.0.1
Enter Starting Port: 20
Enter Ending Port: 100

[+] Port 22 OPEN (SSH)
[+] Port 80 OPEN (HTTP)
[-] Port 21 CLOSED
[-] Port 23 CLOSED

========== SCAN SUMMARY ==========
Total Ports Scanned: 81
Open Ports: 2
Closed Ports: 79
Scan Time: 2.45 seconds

Scan report saved as scan_results.txt
```

## Main Features of CyberShield v1.0

1. **Target IP Input:** Allows users to enter the target IP address.
2. **Port Range Selection:** Allows users to select the starting and ending port numbers.
3. **Multiple Port Scanning:** Scans multiple TCP ports using a loop.
4. **Open and Closed Port Detection:** Displays the status of each scanned port.
5. **Service Name Detection:** Displays common service names such as HTTP, SSH, and HTTPS.
6. **Scan Time Calculation:** Measures the time taken to complete scanning.
7. **Result Saving:** Saves the scanning report in `scan_results.txt`.

## What I Learned

- How to develop a basic cybersecurity tool using Python.
- How TCP
