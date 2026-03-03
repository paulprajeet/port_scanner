# 🛡️ Python Port Scanner

### Overview
A lightweight, high-performance Python-based TCP port scanner designed for security auditing and network analysis. This tool allows users to scan single or multiple IP addresses efficiently with color-coded terminal feedback.

### Features
* **Multi-Target Scanning:** Support for scanning multiple IP addresses separated by commas.
* **Customizable Port Range:** Users can define the specific depth of the scan.
* **Optimized Performance:** Built-in 0.5s timeout prevents the script from hanging on filtered ports.
* **Terminal UI Enhancement:** Green/Yellow color coding for better readability of scan results.
* **Clean Error Handling:** Gracefully ignores closed connections for a noise-free output.

### Technologies Used
* **Python 3**
* **Socket Library** (Native)
* **Termcolor** (Third-party UI library)
* **Git** (Version Control)

### Editing the Project Using Your Preferred IDE
You can work on this project locally using any preferred IDE (VS Code or PyCharm recommended). By cloning the repository, you can easily customize the scanning logic, add multi-threading support, or update the UI.

### Requirements
* **Python 3.x** installed.
* **pip** installed (to manage dependencies).

### How to Run
1. **Clone this repository:** `git clone https://github.com/paulprajeet/port_scanner.git`
2. **Install the necessary dependencies:** `pip install termcolor`
3. **Start the scanner:** `python portscanner.py`

### Disclaimer
**For Educational Purposes Only.** Unauthorized scanning of networks is strictly prohibited. The author is not responsible for any misuse of this tool. Ensure you have explicit permission before scanning any target system.

### License
This project is licensed under the MIT License.
