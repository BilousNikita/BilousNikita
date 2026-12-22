# Nikita Bilous

I build monitoring and alerting setups with Prometheus, Grafana and Docker, and automate routine checks with Bash and Python. I’m interested in **Junior DevOps, NOC and IT Support** roles in central Israel.

[LinkedIn](https://www.linkedin.com/in/nikitabilous/) · Hebrew · English · Russian · Ukrainian

## Selected projects

### [infrastructure-monitoring-lab](https://github.com/BilousNikita/infrastructure-monitoring-lab) [![CI](https://github.com/BilousNikita/infrastructure-monitoring-lab/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/BilousNikita/infrastructure-monitoring-lab/actions/workflows/ci.yml)

A local monitoring lab with Prometheus, Grafana, Alertmanager, Node Exporter and Blackbox Exporter in Docker Compose. A script breaks things on purpose, alerts arrive in about a minute with a link to the runbook, and each of the six alerts has a runbook.

Testing on Windows, macOS and Linux turned up five real problems, among them false disk alerts from WSL2 and Docker Desktop mounts and a container that ignored SIGTERM as PID 1. Each was fixed through a pull request, and the three false alerts are covered by alert rule unit tests. CI checks every config and runs the whole stack end to end.

[Alert rules](https://github.com/BilousNikita/infrastructure-monitoring-lab/tree/main/prometheus/rules) · [Runbooks](https://github.com/BilousNikita/infrastructure-monitoring-lab/tree/main/docs/runbooks) · [CI workflow](https://github.com/BilousNikita/infrastructure-monitoring-lab/blob/main/.github/workflows/ci.yml)

### [linux-ops-toolkit](https://github.com/BilousNikita/linux-ops-toolkit) [![Linux checks](https://github.com/BilousNikita/linux-ops-toolkit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/BilousNikita/linux-ops-toolkit/actions/workflows/ci.yml)

I wrote Bash scripts to check disk usage, memory, CPU load and systemd services. They return Nagios-style exit codes so monitoring tools can distinguish warnings from critical failures.

The Python log scanner groups repeated errors. For example, 300 identical failed SSH logins appear as one entry with a count of 300.

[Resource checks](https://github.com/BilousNikita/linux-ops-toolkit/blob/main/bin/check_resources.sh) · [Log scanner](https://github.com/BilousNikita/linux-ops-toolkit/blob/main/bin/log_scan.py) · [Ubuntu CI workflow](https://github.com/BilousNikita/linux-ops-toolkit/blob/main/.github/workflows/ci.yml)

### [fintracker](https://github.com/BilousNikita/fintracker) [![Fintracker tests](https://github.com/BilousNikita/fintracker/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/BilousNikita/fintracker/actions/workflows/tests.yml)

A Python and SQLite finance tracker with a CLI and a local web dashboard. If row 100 of a CSV file is invalid, the import stops before saving any rows. You can fix the file and retry without duplicating the first 99 transactions.

GitHub Actions runs pytest on Python 3.10, 3.12 and 3.14, then builds and smoke-tests the Docker image.

[Dockerfile](https://github.com/BilousNikita/fintracker/blob/main/Dockerfile) · [Test workflow](https://github.com/BilousNikita/fintracker/blob/main/.github/workflows/tests.yml)

### [DevOps coursework](https://github.com/BilousNikita/devOpsJb)

John Bryce labs in Python, Bash and YAML covering file processing, OS interaction and script automation.

## Tools and training
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)

**Also covered in the John Bryce curriculum**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?logoColor=white)
![ELK Stack](https://img.shields.io/badge/ELK_Stack-005571?logo=elastic&logoColor=white)

- DevOps Engineering student at John Bryce, Tel Aviv
- Computer Science student at The Open University of Israel
- Data Analyst diploma from HackerU, December 2025
