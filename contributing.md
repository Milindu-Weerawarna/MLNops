# Contributing to MLNops

MLNops favors small, evidence-driven changes that are easy to review and safe to operate.

## Ground rules

- Work only with targets you are authorized to assess.
- Never commit credentials, API keys, or captured sensitive data.
- Keep tool output structured as `{"success": true|false, ...}`.
- Validate input before DNS, HTTP, socket, or subprocess activity.
- Convert expected failures into useful error results; do not crash the MCP server.
- Reuse existing dependencies unless a new dependency has a clear operational benefit.

## Development setup

```bash
git clone https://github.com/Milindu-Weerawarna/MLNops.git
cd MLNops
uv sync --locked
uv run pytest tests -q
```

Create a focused branch:

```bash
git switch -c feat/short-description
```

## Add a focused tool

1. Implement the tool in `tools/`.
2. Validate its domain, IP address, URL, or software input.
3. Register it in `server.py`.
4. Document it in `README.md` and `mcp.json`.
5. Add happy-path, invalid-input, and upstream-failure tests.
6. Verify it with the MCP inspector.

```bash
uv run fastmcp dev inspector server.py
```

Minimal contract:

```python
from utils.helpers import is_valid_domain, normalize_domain


def example_tool(domain: str) -> dict:
    domain = normalize_domain(domain)
    if not is_valid_domain(domain):
        return {"success": False, "error": "Invalid domain format"}

    try:
        return {"success": True, "domain": domain, "data": {}}
    except Exception as exc:
        return {"success": False, "error": str(exc)}
```

## Add a tool to `full_recon`

Full-recon tools also need:

1. A registry entry in `tools/signals/registry.py`.
2. A signal extractor in `tools/signals/`.
3. Typed defaults in `tools/signals/extractor.py`.
4. A concise line in `_format_signals_block()`.
5. Correlation rules in `tools/prompts/threat_analysis.py` when justified.
6. Extractor and report-format regression tests.

Execution waves have distinct roles:

| Wave | Role | Examples |
|---|---|---|
| 1 | Lightweight identity and configuration | WHOIS, DNS, TLS, email, ASN |
| 2 | Active inspection and passive discovery | Ports, technology, CT logs |
| 3 | Dependency-driven enrichment | IP reputation after IP resolution |

Use `should_run` and `skip_reason` when another tool must provide data first.

## Test expectations

```bash
uv run pytest tests -q
```

Every feature should cover:

- valid input and expected output;
- invalid input;
- timeout or upstream failure;
- skipped prerequisites, when applicable;
- the exact normalized signal contract.

Use mocks for external services. Use `scanme.nmap.org` only when a real public Nmap target is necessary.

## Pull-request checklist

- [ ] Scope is focused and described clearly.
- [ ] Inputs are normalized and validated.
- [ ] Errors return structured results.
- [ ] Tests cover success and failure paths.
- [ ] The full suite passes.
- [ ] README and MCP metadata reflect user-facing changes.
- [ ] No credentials or unauthorized scan data are included.

Questions and proposals belong in [GitHub Issues](https://github.com/Milindu-Weerawarna/MLNops/issues).