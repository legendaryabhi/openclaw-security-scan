# Contributing to OpenClaw Security Scan

First off, thanks for taking the time to contribute! 🎉

The goal of this project is to provide a comprehensive, zero-dependency security scanner for OpenClaw runtimes. We want to keep it simple, fast, and effective.

## Code Style

This project uses **pure Bash**. To ensure compatibility and quality:

1.  **No External Dependencies**: We rely on standard tools (`grep`, `awk`, `sed`, `stat`, `curl`). Avoid adding requirements like Python, Node.js, or jq unless absolutely necessary and properly checked for.
2.  **Linting**: All shell code must pass [ShellCheck](https://www.shellcheck.net/).
    ```bash
    shellcheck scan.sh
    ```
3.  **Formatting**: Use 4 spaces for indentation.

## How to Contribute

1.  **Fork the repo** and create your branch from `main`.
2.  **Add your changes**. If you are adding a new check:
    - Add a new function `check_your_feature`.
    - Add it to `run_all_checks`.
    - Add corresponding `FIX_ACTIONS` if it's fixable.
3.  **Test your changes**. Run the scan locally and verify the output.
    ```bash
    ./scan.sh scan
    ```
4.  **Update Documentation**: If you added a check, please update the "Security Checks" table in `README.md`.
5.  **Submit a Pull Request**.

## Developing

### Running Locally

```bash
# Make it executable
chmod +x scan.sh

# Run scan
./scan.sh --version
./scan.sh scan
```

### Adding a New Check

Template for a new check:

```bash
check_new_feature() {
    local issue_found=0

    # Logic to check config or system state
    # ...

    if [[ $issue_found -eq 1 ]]; then
        add_critical "Description of the critical issue"
        FIX_ACTIONS+=("fix_new_feature")
    else
        add_pass "Feature is securely configured"
    fi
}
```

## Community

- Be respectful and kind.
- Focus on constructive feedback.
