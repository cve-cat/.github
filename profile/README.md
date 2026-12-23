# cve.cat

[cve.cat](https://cve.cat/) is an open threat intelligence project for
defensive security engineers, SOCs, and CISOs. It helps teams prioritize
vulnerabilities using evidence of exploitation, risk signals, and
human-reviewed summaries.

The project's public data brings together signals including CISA and ENISA
known-exploited vulnerability lists, VulnCheck KEV, EPSS, honeypot
sightings, and more. Explore the [site](https://cve.cat/), learn about its
[approach](https://cve.cat/about/), or browse the
[data feeds](https://cve.cat/feeds/).

## Tools

- [cvecat-cli](https://github.com/cve-cat/cvecat-cli) is the CLI implementation
  for interacting with cve.cat outside of the browser. Automatable at the shell,
  provides all the same data but in a complete package that can be readily
  folded into scheduled jobs, alerting, pipelines, system auditing, or just to
  have handy.
- [Signals by cve.cat](https://github.com/cve-cat/signals-action) is a GitHub
  Action that matches scanner findings against exploitation signals and
  reports vulnerabilities that meet your criteria.
- [cvecat-mcp](https://github.com/cve-cat/cvecat-mcp) is a read-only MCP
  server for querying cve.cat data from an AI assistant, including checking
  findings and exploring affected products.

**cve.cat is not a guaranteed perfect vulnerability database**: a missing signal
does not mean a vulnerability is safe. Check vendor advisories and use common
sense when determining your risk level for a given vulnerability.
