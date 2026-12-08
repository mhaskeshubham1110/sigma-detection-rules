# Sigma Detection Rules

A small collection of Sigma detection rules for common attacker behaviour on Windows, each mapped to MITRE ATT&CK.

> **Status:** experimental. These rules have not been tuned against production data, so expect false positives and test before deploying.

## Rules

| Rule | ATT&CK | Level |
|------|--------|-------|
| [Suspicious encoded PowerShell](rules/encoded_powershell.yml) | T1059.001 | medium |
| [Scheduled task created via schtasks](rules/schtasks_create.yml) | T1053.005 | low |
| [Event logs cleared via wevtutil](rules/wevtutil_clear_logs.yml) | T1070.001 | medium |
| [Suspicious process access to LSASS](rules/lsass_access.yml) (needs Sysmon Event ID 10) | T1003.001 | medium |

## Using the rules

Convert them to your SIEM's query language with sigma-cli (https://github.com/SigmaHQ/sigma-cli), for example:

```bash
pip install sigma-cli
sigma plugin install splunk
sigma convert -t splunk -p sysmon rules/
```

See the Sigma documentation for the backends and pipelines available.

## Why these four

Each one is a technique a SOC analyst sees often in triage: obfuscated execution, persistence, defence evasion and credential theft. Every rule lists its known false positives so an analyst knows what to check first.

## License

MIT
