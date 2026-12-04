# Lab 6 – Scanning
## Lab A: Nmap Port Scanning

**Individual Practical Report**

| | |
|---|---|
| **Student Name** | Siti Nurzulyana binti Yusree |
| **Student ID** | 52215125509 |
| **Course** | IKB21403 – Vulnerability Analysis |
| **Lab** | Lab 6 – Scanning (Lab A: Nmap Port Scanning) |
| **Tools Used** | Kali Linux, Nmap, Python HTTP Server |

---

## Introduction

This practical is about using Nmap to check an open port and find out what service is running behind it. I set up a simple local web server in Kali Linux using Python, then scanned it with Nmap from a second terminal. The main target was my own machine (localhost, 127.0.0.1), so most of the activity stayed inside my own lab environment. I tried several different Nmap options to see how the output changes, scanned different port ranges, and finished by scanning an external practice host to compare the results.

## Objectives

- Set up a simple HTTP server on TCP port 8000.
- Use Nmap to check whether port 8000 is open.
- Try different Nmap scan options (`-sV`, `-v`, `-sT`, `-A`) and compare the output.
- Scan different port ranges and an external host to see how the results change.

## Tools and Environment

- Kali Linux 2026.1 running in Oracle VirtualBox.
- Nmap 7.98 for port and service scanning.
- Python 3 built-in HTTP server providing the test service on TCP port 8000.

---

## Procedure

### Step 1: Update the package list

I opened the Kali terminal and ran `sudo apt update` to refresh the system's package information before starting. The output showed the repositories being read and reported that 2138 packages could be upgraded.

```bash
sudo apt update
```

![Updating the package information with sudo apt update](images/01-apt-update.png)

### Step 2: Create the working folders

I created a folder called `lab` and moved into it, then created a subfolder called `http-server` and moved into that. The prompt updated to `~/lab/http-server` to confirm the location. (The “File exists” message simply means the folders were already created in an earlier session, which is not an error.)

```bash
mkdir lab
cd lab
mkdir http-server
cd http-server
```

![Creating the lab and http-server folders](images/02-mkdir.png)

### Step 3: Create and check the test page

Inside the `http-server` folder I created an `index.html` file with the heading “Welcome to the Nmap Lab” using the `echo` command, then used `cat index.html` to confirm the content had been saved correctly.

```bash
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
cat index.html
```

![Creating index.html and checking its contents with cat](images/03-index-html.png)

### Step 4: Start the Python HTTP server

I started the server from the `http-server` folder. The terminal showed “Serving HTTP on 0.0.0.0 port 8000”, which means the test service was now running and ready to be scanned. This terminal was left running while I scanned from a second terminal.

```bash
python3 -m http.server 8000
```

![Starting the Python HTTP server on port 8000](images/04-http-server.png)

### Step 5: Basic Nmap port scan

From a second terminal I ran a basic scan against the port. Nmap reported port 8000/tcp as open and labelled the service as `http-alt`.

```bash
nmap -p 8000 localhost
```

![Basic Nmap scan showing TCP port 8000 as open](images/05-basic-scan.png)

> **What is the output?**
> Port 8000/tcp is shown as **open**, and Nmap labels the service as `http-alt`. This label is only Nmap's guess taken from its services file (port 8000 is commonly used as an alternative HTTP port); it is not a confirmed check of the actual software running there.

### Step 6: Service and version detection (-sV)

The `-sV` option asks Nmap to probe the service and identify its version. Instead of just the `http-alt` label, Nmap reported the service as `http` running **SimpleHTTPServer 0.6 (Python 3.13.12)**, which matches the Python server I had started.

```bash
nmap -sV -p 8000 localhost
```

![Service/version detection identifying the Python HTTP server](images/06-version-sV.png)

### Step 7: Verbose scan (-v)

The `-v` option runs the same scan but prints more detail while it works. The verbose output showed the stages of the scan, including “Initiating SYN Stealth Scan” and “Discovered open port 8000/tcp”, before giving the same final result of port 8000 open.

```bash
nmap -v -p 8000 localhost
```

![Verbose scan output showing the scan stages](images/07-verbose-v.png)

### Step 8: TCP connect scan (-sT)

The `-sT` option performs a full TCP connect scan, meaning it completes the normal three-way handshake instead of using half-open raw packets. The result again showed port 8000 open with the `http-alt` label, confirming the earlier scans.

```bash
nmap -sT -p 8000 localhost
```

![TCP connect scan confirming port 8000 is open](images/08-connect-sT.png)

> **Is there any difference in the output?**
> Yes, but mostly in the level of detail and the method, not in the final answer. The basic scan only gives the port state plus a service label (`http-alt`). Adding `-sV` adds real service and version detection (SimpleHTTPServer 0.6, Python 3.13.12). The `-v` option does not change the result but shows the scan steps as they happen. The `-sT` option changes the scanning technique (a full TCP connect instead of the default SYN scan) but still returns the same open result. So every method agreed that port 8000 was open — the options just change how much information is shown and how the scan is performed.

### Step 9: Scan different port ranges

To see how the chosen range affects the result, I scanned ports 1–100 and 1–1000 on localhost. Both scans reported all of the scanned ports as closed and did **not** show port 8000, because 8000 is outside both ranges. This shows that Nmap only checks the ports you tell it to, so the range has to actually include the port you are looking for.

```bash
nmap -p 1-100 localhost
nmap -p 1-1000 localhost
```

![Scanning ports 1-100 and 1-1000 on localhost](images/09-port-ranges.png)

### Step 10: Scan another host (Question 12)

I then scanned a different host to compare, using `scanme.nmap.org`, which is a server Nmap provides specifically for legal scanning practice. The 1–100 scan found ports 21 (ftp), 22 (ssh) and 80 (http) open. The wider 1–1000 scan found the same three open ports, with most of the remaining ports reported as filtered (no response), which usually means a firewall is dropping the packets.

```bash
nmap -p 1-100 scanme.nmap.org
nmap -p 1-1000 scanme.nmap.org
```

![Scanning scanme.nmap.org across the 1-100 and 1-1000 port ranges](images/10-scanme.png)

> **Question 12 – scan one other site (first 100 ports, then 1–1000):**
> On `scanme.nmap.org`, the 1–100 scan found ports 21/ftp, 22/ssh and 80/http open. The 1–1000 scan returned the same three open ports (they all sit below 100), with the rest filtered. Because the open ports here all fall within the first 100, the wider range did not reveal anything new in this case — but it still confirms that the chosen port range decides how much of the host is actually checked.

### Step 11: Extra feature – aggressive scan (-A)

Following the task's suggestion to look at `nmap --help` and try other features, I ran an aggressive scan with `-A`, which combines OS detection, version detection, script scanning and traceroute. For port 8000 it confirmed SimpleHTTPServer 0.6 (Python 3.13.12), added HTTP script results such as the server header, and estimated the operating system as Linux (kernel 5.x–6.x). This shows how a single option can return much more detail than a basic port scan.

```bash
nmap -A -p 8000 localhost
```

![Aggressive scan (-A) returning version, HTTP script and OS details](images/11-aggressive-A.png)

---

## Findings and Analysis

Across all of the scans, TCP port 8000 was consistently reported as open while the Python HTTP server was running. The basic scan only labelled it `http-alt`, but the service/version scan identified it properly as SimpleHTTPServer 0.6 (Python 3.13.12), and the aggressive scan added OS and HTTP details on top of that. The verbose SYN scan and the TCP connect scan both agreed that the port was open, which shows the result is reliable regardless of the technique used. Scanning the 1–100 and 1–1000 ranges on localhost returned nothing for the server because 8000 sits outside those ranges — a clear reminder that the port range must include the target port. The external scan of `scanme.nmap.org` behaved like a normal internet-facing host, exposing FTP (21), SSH (22) and HTTP (80) while filtering the rest.

## Conclusion

This practical showed how Nmap can be used to find open ports and identify the services behind them. I set up a local HTTP server on port 8000, confirmed that it was open, and saw how different options change the output: `-sV` adds version detail, `-v` shows the scanning process, `-sT` changes the scan method, and `-A` gives the most complete picture. I also learned that the chosen port range directly affects what Nmap reports, and I compared a local target with the official `scanme.nmap.org` practice host. Overall, this gave me a clearer understanding of the scanning stage of a vulnerability assessment and how to read Nmap's output responsibly.
