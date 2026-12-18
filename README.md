# Nikita Bilous

DevOps student at John Bryce in Israel. I build Python command-line tools and practice troubleshooting Linux systems.

[LinkedIn](https://www.linkedin.com/in/nikita-bilous-32a5392b9/) · Hebrew, English, Russian and Ukrainian

## [fintracker](https://github.com/BilousNikita/fintracker) · Python, SQLite, pytest

I built a finance tracker with a command-line interface and a local web dashboard. Two practical questions shaped the design.

- **What happens if row 100 of a CSV file is invalid?** The importer validates every row before saving any transactions. You can fix the file and retry without duplicating the first 99 rows.
- **How do you keep balances accurate?** The database stores amounts as integer cents to avoid floating-point rounding errors.

The [GitHub Actions workflow](https://github.com/BilousNikita/fintracker/blob/main/.github/workflows/tests.yml) runs pytest and checks that the CLI starts on Python 3.10, 3.12 and 3.14.

[Explore the tests](https://github.com/BilousNikita/fintracker/tree/main/tests) · [Try the CLI](https://github.com/BilousNikita/fintracker#usage)

## Linux practice

In a recent lab, I searched logs for kernel panic messages and checked disk usage against a warning threshold. I’m interested in applying these skills in IT support, network operations or junior DevOps roles in central Israel.
