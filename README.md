🛡️ Python Port Scanner
Overview
This is a lightweight network security tool designed to scan IP addresses for open TCP ports. It is built to help developers and students understand socket programming, network connectivity, and basic cybersecurity auditing.

Features
Single & Multi-Target Scanning: Scan one IP or a list of IPs separated by commas.

Custom Port Range: Choose the specific number of ports you want to audit.

Connection Timeout: Optimized with a 0.5s timeout to ensure fast scanning without hanging.

Colorized Terminal Output: Uses termcolor to highlight open ports and scan status.

Error Handling: Silently skips closed or filtered ports for a clean interface.

Clean UI: Simple command-line prompts for ease of use.

Technologies Used
Python 3

Socket Library (Built-in)

Termcolor (For UI enhancement)


Editing the Project Using Your Preferred IDE
You can work on this script locally using any preferred IDE (VS Code or PyCharm recommended).
By cloning the repository, you can customize the timeout settings, add multi-threading, or update the UI and push your changes easily.

Requirements
Python 3.x installed

pip (Python package manager) installed

How to Run
Clone this repository: https://github.com/paulprajeet/port_scanner.git

Navigate to the folder: cd port_scanner

Install the necessary dependencies: pip install termcolor

Run the script: python portscanner.py

Disclaimer
For Educational Purposes Only. Unauthorized scanning of networks is strictly prohibited. The author is not responsible for any misuse of this tool. Always ensure you have explicit permission before scanning any target.
