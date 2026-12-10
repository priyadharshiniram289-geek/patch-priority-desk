# Patch Priority Desk

A decision-support tool for a typical Irish retail bank's Head of Operations: which software products get this week's 3 emergency patch slots.

- **Live page:** https://priyadharshiniram289-geek.github.io/patch-priority-desk/
- **Evidence it uses:** a stored summary computed once from the NIST National Vulnerability Database joined to the CISA Known Exploited Vulnerabilities list (`tool_summary.json`), the live CISA list and FIRST.org EPSS scores read at each question, and the bank's Google Sheet.
- **How it works:** the page calls a Google Apps Script web app, which applies the Decision Policy in code and asks Claude (claude-haiku-5-5) only to explain the results. The API key is kept server-side in Script Properties; it is in no file in this repository.
- Bank settings in the Sheet are fictional. The open_cves backlog is illustrative: the CVE IDs and EPSS values are real, but the products and flaws were chosen so each policy rule is exercised.

AI can make mistakes; a person makes the final decision.

Student project for Big Data and AI in Business (BDAIB), National College of Ireland, 2026.
