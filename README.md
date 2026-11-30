README
 · MD


# TCP Port Scanner
 
A multithreaded TCP port scanner written in Python for a Computer Networks course project. It detects open, closed, and filtered ports, identifies common services, grabs banners, and optionally performs a SYN (half-open) scan using Scapy.
 
> **Legal notice:** Only scan systems you own or have explicit permission to test. Unauthorized scanning may be illegal (for example, under India's IT Act, 2000) and can violate your institution's network policy. See [Safe targets](#safe-targets-for-testing).
 
---
 
## Table of Contents
 
1. [Features](#features)
2. [How it works](#how-it-works)
3. [Requirements](#requirements)
4. [Installation](#installation)
5. [Usage](#usage)
6. [Example output](#example-output)
7. [Project structure](#project-structure)
8. [Design decisions](#design-decisions)
9. [Testing and validation](#testing-and-validation)
10. [Troubleshooting](#troubleshooting)
11. [Limitations](#limitations)
12. [Safe targets for testing](#safe-targets-for-testing)
13. [Future work](#future-work)
14. [License](#license)
---
 
## Features
 
- **TCP Connect scan** using the standard socket API (no special privileges needed)
- **SYN scan** (optional, `--syn`) using Scapy raw packets (requires root/admin)
- **Three-state classification:** open, closed, filtered
- **Multithreaded** scanning with a configurable worker count
- **Flexible port input:** single (`80`), range (`1-1024`), or list (`22,80,443`)
- **Service detection** via the standard `getservbyport` lookup
- **Banner grabbing** for open ports (`--banner`)
- **Report output** to the terminal and optionally to a file
- **Robust error handling:** bad hostnames, invalid ports, Ctrl+C, and more
---
 
## How it works
 
### Port states
 
A port is a 16-bit number (0-65535) that identifies a service on a host. The scanner infers each port's state from how the target responds to a TCP connection attempt:
 
| State | What the scanner observes | Meaning |
|---|---|---|
| **Open** | Three-way handshake completes (SYN, SYN+ACK, ACK) | A service is listening |
| **Closed** | RST received (connection refused) | Host is reachable, nothing is listening |
| **Filtered** | No reply, timeout | A firewall is likely dropping packets |
 
### Scan types
 
| Scan | Method | Privileges |
|---|---|---|
| **Connect** (default) | Calls `connect_ex()`, so the OS completes the full handshake | None |
| **SYN** (`--syn`) | Sends a SYN, reads the reply, then sends RST instead of ACK | Root / Administrator |
 
```
Connect scan:  SYN  ->  SYN+ACK  ->  ACK        (connection established)
SYN scan:      SYN  ->  SYN+ACK  ->  RST        (connection never completed)
```
 
### Why threads?
 
Scanning is I/O bound: most of the time is spent waiting for replies or timeouts. Python threads release the GIL while waiting on sockets, so many ports can be probed in parallel. Scanning 1000 filtered ports with a 1 s timeout takes roughly 1000 s sequentially but about 10 s with 100 threads.
 
---
 
## Requirements
 
- Python 3.9 or newer
- Scapy (only for `--syn`)
- Wireshark (optional, for observing packets)
- Nmap (optional, for validating results)
---
 
## Installation
 
```bash
git clone https://github.com/<your-username>/port-scanner.git
cd port-scanner
 
# Optional: virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
 
# Only needed for the SYN scan
pip install scapy
```
 
The Connect scan uses only the Python standard library.
 
---
 
## Usage
 
```
python scanner.py -t TARGET [-p PORTS] [--threads N] [--timeout SECONDS]
                  [--banner] [--syn] [--show-all] [-o FILE]
```
 
### Arguments
 
| Flag | Description | Default |
|---|---|---|
| `-t`, `--target` | Hostname or IP address to scan (required) | none |
| `-p`, `--ports` | Ports to scan: `80`, `1-1024`, or `22,80,443` | `1-1024` |
| `--threads` | Number of worker threads (capped at 500) | `100` |
| `--timeout` | Per-port timeout in seconds | `1.0` |
| `--banner` | Grab service banners from open ports | off |
| `--syn` | Use SYN scan (needs root/admin and Scapy) | off |
| `--show-all` | List closed and filtered ports too | off |
| `-o`, `--output` | Save the report to a file | none |
 
### Examples
 
```bash
# Scan the well-known ports on your own machine
python scanner.py -t 127.0.0.1
 
# Scan specific ports with banner grabbing
python scanner.py -t 127.0.0.1 -p 22,80,443,8000 --banner
 
# Full port range, faster, saved to a file
python scanner.py -t scanme.nmap.org -p 1-65535 --threads 300 --timeout 0.5 -o reports/full_scan.txt
 
# SYN scan (Linux/macOS)
sudo python scanner.py -t 127.0.0.1 -p 1-1024 --syn
```
 
---
 
## Example output
 
```
Scan report for scanme.nmap.org (45.33.32.156)
 
PORT     STATE     SERVICE   BANNER
22/tcp   open      ssh       SSH-2.0-OpenSSH_6.6.1p1
80/tcp   open      http      HTTP/1.1 200 OK
 
Open: 2 | Closed: 1020 | Filtered: 2
Scan completed in 4.31 s
```
 
By default only open ports are listed, as Nmap does. Use `--show-all` to see every port.
 
---
 
## Project structure
 
```
port-scanner/
├── scanner.py            # Main program
├── tests/
│   └── test_scanner.py   # Unit checks for parsing and scanning
├── reports/              # Saved scan output
└── README.md
```
 
### Functions in `scanner.py`
 
| Function | Purpose |
|---|---|
| `parse_args()` | Reads command-line options |
| `resolve_target()` | Converts hostname to IP; exits cleanly on DNS failure |
| `parse_ports()` | Turns `1-100,443` into a sorted, validated list |
| `scan_port()` | Connect scan of one port; returns open/closed/filtered |
| `syn_scan_port()` | SYN scan of one port using Scapy |
| `get_service()` | Maps a port number to a service name |
| `grab_banner()` | Reads the greeting from an open service |
| `run_scan()` | Runs scans in a thread pool and collects results |
| `print_report()` | Formats and prints the summary |
 
Every result is a dictionary:
 
```python
{"port": 80, "state": "open", "service": "http", "banner": "nginx/1.18"}
```
 
---
 
## Design decisions
 
- **`connect_ex()` over `connect()`:** it returns an error code rather than raising an exception, which makes it easy to distinguish open (`0`), closed (`ECONNREFUSED`), and filtered (timeout).
- **Timeouts on every socket:** without them, a filtered port can hang the scanner for around two minutes.
- **`ThreadPoolExecutor.map`:** preserves input order, so the output is already sorted.
- **Banners only for open ports:** avoids wasting time on closed or filtered ports.
- **Sequential version kept as a reference:** used to verify that the threaded version returns identical results.
- **Thread cap of 500:** higher counts risk "too many open files" errors.
---
 
## Testing and validation
 
### 1. Local test server
 
```bash
python -m http.server 8000
python scanner.py -t 127.0.0.1 -p 1-10000 --banner
```
 
Port 8000 should show as **open** with an `HTTP/1.0 200 OK` banner.
 
### 2. Unit checks
 
```bash
python -m pytest tests/
```
 
Covers `parse_ports("1-3,80")` returning `[1, 2, 3, 80]`, invalid input such as `"0"` or `"70000"` raising an error, and open and closed detection on localhost.
 
### 3. Compare with Nmap
 
```bash
nmap -sT -p 1-1024 127.0.0.1
python scanner.py -t 127.0.0.1 -p 1-1024
```
 
The open-port lists should match.
 
### 4. Observe packets in Wireshark
 
Capture on the loopback interface with the filter `tcp.port == 8000`:
 
- **Connect scan:** SYN, SYN+ACK, ACK
- **SYN scan:** SYN, SYN+ACK, RST
---
 
## Troubleshooting
 
| Problem | Likely cause and fix |
|---|---|
| `Cannot resolve host` | Typo in the hostname or no internet or DNS |
| Everything shows filtered | Timeout too short for the network; try `--timeout 2` |
| `Too many open files` | Lower `--threads` or raise the OS limit (`ulimit -n 2048`) |
| `--syn` fails with permission error | Run with `sudo` (Linux/macOS) or an Administrator terminal (Windows) |
| `--syn` fails to import Scapy | Run `pip install scapy`. On Windows, also install Npcap |
| Scan is slow | Increase `--threads` or lower `--timeout` (trade-off: accuracy) |
 
---
 
## Limitations
 
- TCP only; no UDP scanning
- Firewalls and rate limiting can produce misleading "filtered" results
- Modern IDS/IPS systems easily detect both scan types, so SYN scanning is not truly stealthy
- No IPv6 support
- No OS fingerprinting or service version detection beyond simple banners
---
 
## Safe targets for testing
 
- `127.0.0.1` (your own machine)
- `scanme.nmap.org`, which the Nmap project explicitly permits for light testing
- A virtual machine or lab network you set up yourself
- Your own home router
Never scan college, corporate, or third-party systems without written permission.
 
---
 
## Future work
 
- UDP scanning
- `asyncio` version for much higher concurrency
- IPv6 support
- CIDR range scanning (e.g., `192.168.1.0/24`)
- JSON and CSV export
- Service version detection and OS fingerprinting
---
 
## License
 
Released under the MIT License for educational use. Add a `LICENSE` file to your repository if you publish it.
 
---
 
## Author
 
**Your Name**: Computer Networks course project
Replace the placeholders above (GitHub username, name, course details) before submitting.
