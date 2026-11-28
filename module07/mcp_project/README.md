# Build and Audit an MCP Server

IT7075C Applied AI for Cybersecurity, Mini Project 6. A Model Context Protocol server built with FastMCP that exposes simulated recon tools to any MCP client over stdio: a canned port scan, the lecture's CVE lookup, a version-aware CVE lookup, and my own `check_port_policy` tool that judges every open port on a host against a site firewall policy. I added a fictional engineering host (10.0.0.30: Apache, RDP and a SOLIDWORKS FlexNet license server) and real, cited knowledge base entries for nginx, PostgreSQL, RDP and FlexNet. The notebook connects as a client, discovers the tools, and sorts every answer into grounded, blind spot, wrong version or true gap, before and after the new knowledge and again with one entry made vague on purpose. Everything is simulated and offline: no packets leave the machine.

| File | Contents |
|---|---|
| `mcp_notebook.ipynb` | Practice client (Parts 1 to 7) and my client and measurement (Part 8), saved with outputs |
| `project_mcp_server.py` | The extended server, including host 10.0.0.30 and `check_port_policy` |
| `project_cve_kb.md` | Knowledge base with my four entries; `project_cve_kb_course.md` is the course original |
| `expected_cves.json` | Expected section and CVE for every service; `expected_cves_course.json` is the ground truth for the course KB |
| `results_mine.csv` | Every answer from both lookup tools and my policy tool, for the before, after and vague knowledge bases |
| `SOURCES.md` | Citations for the knowledge I added |

Run locally: `pip install "mcp>=1.0.0,<2"`, then run the notebook top to bottom from this folder. The server uses the mcp 1.x `FastMCP` API.
