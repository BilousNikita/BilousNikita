# Nikita Bilous

DevOps student at John Bryce (Tel Aviv) and Computer Science student at The Open University of Israel. I build Python command-line tools and practice troubleshooting Linux systems.

Open to **IT Support, NOC and Junior DevOps** roles in central Israel.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-nikitabilous-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nikitabilous/)

**Tech I use**

![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)

**Learning now at John Bryce**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?logoColor=white)
![ELK Stack](https://img.shields.io/badge/ELK_Stack-005571?logo=elastic&logoColor=white)

## [linux-ops-toolkit](https://github.com/BilousNikita/linux-ops-toolkit) · Bash, Python, systemd

Health checks a NOC engineer runs every day: disk, memory and CPU load against thresholds, systemd service states, and a log scanner that groups repeated errors (300 failed SSH logins become one issue ×300). Nagios-style exit codes, so the scripts plug into cron or monitoring. CI runs ShellCheck, pytest and then the scripts on a real Ubuntu runner.

## [fintracker](https://github.com/BilousNikita/fintracker) · Python, SQLite, pytest, Docker

I built a finance tracker with a command-line interface and a local web dashboard. Two practical questions shaped the design.

- **What happens if row 100 of a CSV file is invalid?** The importer validates every row before saving any transactions. You can fix the file and retry without duplicating the first 99 rows.
- **How do you keep balances accurate?** The database stores amounts as integer cents to avoid floating-point rounding errors.

It ships with a Dockerfile and docker-compose (non-root user, data in a volume, UI published on localhost only). The [GitHub Actions workflow](https://github.com/BilousNikita/fintracker/blob/main/.github/workflows/tests.yml) runs pytest on Python 3.10, 3.12 and 3.14, then builds and smoke-tests the Docker image.

[Explore the tests](https://github.com/BilousNikita/fintracker/tree/main/tests) · [Try the CLI](https://github.com/BilousNikita/fintracker#usage)

## [DevOps coursework](https://github.com/BilousNikita/devOpsJb) · Python, Bash, YAML

Labs from the John Bryce DevOps Engineer program: core Python, OOP, working with files and the OS, YAML configuration, running Bash and batch scripts, plus weekly homework.

## Education

- B.Sc. Computer Science — The Open University of Israel
- DevOps Engineer program — John Bryce
- Data Analyst diploma — HackerU

**Languages:** Hebrew · English · Russian · Ukrainian
