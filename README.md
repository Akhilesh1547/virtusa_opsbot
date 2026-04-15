# 🛡️ OpsBot - Log Analyzer & Security Alert System

##  Overview
OpsBot is a Python-based automation tool designed to analyze server log files and detect potential security threats. It filters out unnecessary log data and highlights critical events like errors and failed login attempts.

---

##  Business Problem
IT teams manually analyze thousands of log lines daily to detect suspicious activities such as failed login attempts. This process is time-consuming and inefficient.

---

##  Solution
OpsBot automates log analysis by:
- Filtering important security-related logs
- Counting error occurrences
- Generating a summarized alert report

---

##  Features
- 📂 Reads large log files efficiently
- 🔍 Detects keywords: `CRITICAL`, `ERROR`, `FAILED LOGIN`
- 📊 Counts frequency of each error type
- 📄 Generates filtered alert reports
- 📁 Displays report file size using OS module

---

##  Tech Stack
- Python
- File Handling
- Regex (optional)
- OS Module

---

##  Project Structure

OpsBot/
│── main.py
│── parser.py
│── analyzer.py
│── reporter.py
│── utils.py
│
│── logs/
│ └── server.log
│
│── output/


---

## ▶️ How to Run

1. Clone the repository:

git clone https://github.com/Akhilesh1547/virtusa_opsbot.git


2. Navigate into project:

cd OpsBot


3. Run the script:

python main.py


---

##  Sample Input (Before)

INFO System running
ERROR Database failed
CRITICAL Disk low
FAILED LOGIN from IP 192.168.1.1


---

##  Sample Output (After)

ERROR Database failed
CRITICAL Disk low
FAILED LOGIN from IP 192.168.1.1


---

##  Future Enhancements
- 🚨 Real-time log monitoring
- 📧 Email alerts for suspicious activity
- 🌐 Dashboard using Streamlit
- 🤖 AI-based anomaly detection

---

## 👨‍💻 Author
Akhilesh Rudrabhatla
