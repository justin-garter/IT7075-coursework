# Alert Triage Agent with LangGraph

IT7075C Applied AI for Cybersecurity, Mini Project 5. A small LangGraph agent that decides whether a security alert gets escalated to an analyst or closed. A `classify` node sets a risk level from a keyword list, an `enrich` node calls two tool stubs (`asset_lookup` for asset criticality and environment, `change_lookup` for approved maintenance), and a conditional edge routes the alert to `investigate` or `quick_close` using that context before the keyword risk. The agent runs on 12 alerts written for a fictional aerospace and defense manufacturer (6 to escalate, 6 to close), and each change to the word list and to the graph is scored on three outcomes: caught, missed and over-escalated. Every node is plain Python, so the notebook runs offline and the results are exact and reproducible.

| File | Contents |
|---|---|
| `agent_notebook.ipynb` | Practice graph (Parts 1 to 8) and my alerts, tuning and graph change (Part 9), saved with outputs |
| `my_alerts.json` | The 12 labelled alerts |
| `SOURCES.md` | The alert types each alert is modeled on |
| `results_mine.csv` | Caught, missed and over-escalated for each change, with the alert IDs behind each error |
| `alerts.json`, `results.csv` | Course alerts and keyword sweep used in Parts 6 and 7 |

Run locally: `pip install langgraph`, then run the notebook top to bottom from this folder.
