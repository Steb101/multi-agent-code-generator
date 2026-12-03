# Multi-Agent Code Generator

Architect, coder and tester agents on Gemini that design, write and test a complete app through a custom MCP tool server.

**Write-up and live demo:** https://steb.inc/projects/multi-agent-code-generator

## About

A multi-agent system that turns a plain-language request into a working, tested Python application. An Architect agent drafts the design, a Coder agent writes the modules, and a Tester agent writes and runs a pytest suite against the result.

The agents never touch the file system directly. Every file write, test run and usage report goes through a custom MCP (Model Context Protocol) server, so the tool surface is small, logged and easy to swap. A usage tracker records API calls and tokens per agent, and a Flask GUI lets a user type a request and watch the build.

The repository includes the last application the system generated: a "Culture Facts" terminal app with its JSON data and test suite. That run shipped a mismatch the generated tests expose: the service code reads the data as a list while the data file the coder wrote is keyed by name.

## Highlights

- Orchestrator that hands one agent's output to the next (architect → coder → tester)
- MCP server exposing file I/O, a pytest runner and usage statistics as tools
- Per-agent token and call accounting written to a JSON report
- Flask front end for entering requests and running builds

## Tech

Python · Google Gemini · Model Context Protocol · Flask · pytest

## Run it

```bash
pip install -r requirements.txt
export GEMINI_API_KEY="your-key"      # PowerShell: $env:GEMINI_API_KEY="your-key"
python run_system.py                  # build the app from a request
python -m gui.app                     # or use the Flask GUI
python run_test.py                    # run the generated tests through the MCP server
```

Full setup notes: [docs/SETUP.md](docs/SETUP.md).

## Credits

Author: Youssef Dessouky.

---

Built at UC Irvine (2025).
