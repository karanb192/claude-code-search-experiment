# Demo limits

- The demo checks two text answers against PyPI at run time. Package releases can change between runs.
- The offline session has no search tool. The script itself needs internet access for PyPI and Claude Code.
- The search session also gets instructions to verify changing facts. A run with no recorded search or a failed lookup exits with a warning.
- The original starting projects, grading scripts and run logs are separate. The demo covers only the Python package task.
