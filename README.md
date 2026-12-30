# SOC/SIEM Detection Home Lab

A home lab where I used Wazuh to detect and investigate a simulated SSH brute-force attack.

## Lab setup

| Machine | Role |
| --- | --- |
| wazuh-server | Wazuh SIEM (also played the attacker) |
| linux-victim | Monitored target running the Wazuh agent |

Both are Ubuntu Linux virtual machines running in UTM on an Apple Silicon Mac.

## Incident report: SSH brute force on linux-victim

**Date:** December 30, 2026

### Summary

Wazuh detected an SSH brute-force attempt against linux-victim using the nonexistent username `fakeuser`. This was a planned test, with wazuh-server playing the attacker.

### Alert details

| Field | Value |
| --- | --- |
| Time of level 10 alert | Dec 30, 19:04:46 UTC (11:04:46 Pacific) |
| Target | linux-victim |
| Source IP | 192.168.64.x (last number hidden) |
| Username tried | fakeuser |
| Rule | 5712, level 10: brute force |
| Related rule | 5710, level 5: nonexistent user |
| MITRE ATT&CK | Brute Force, Password Guessing, SSH |
| Alerts matching rules 5710 and 5712 | 10 |

### Analysis

The repeated failures are consistent with password guessing and match the planned test. The username does not exist, so these attempts could not log in to that account. Successful logins from the source IP under other usernames have not yet been checked.
