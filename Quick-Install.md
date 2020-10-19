# Quick Install

1. Install Python 3.6+.
2. If you've used the SafetyCulture Python SDK before, uninstall the SDK before you continue. If you're unsure, run the command anyway: `pip uninstall safetyculture-sdk-python`.
3. Run `pip install pipx`.
4. Run `pips install iauditor_exporter`
5. Run `ia_exporter --setup` to configure the iAuditor Exporter tool.
6. Run `ia_exporter --format sql` to bulk export inspections to CSV. [Install the relevant driver](https://docs.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server?view=sql-server-ver15) if you need SQL support. You can also [export to other formats](../../script-setup/config/), such as CSV and PDF.

!!! Tip
    If you use macOS and installed Python using Brew, you may need to use `python3` instead of `python` for the command line, similarly `pip3` instead of `pip`.