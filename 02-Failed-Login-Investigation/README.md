# Project 002 — Windows Failed Login Investigation

[Portfolio home](../README.md)

## Method

Enabled failure auditing and generated authorised local authentication failures. Investigated Windows Event 4625 and Wazuh rule 60122 (level 5).

## Findings

Reviewed interactive logon type 2 and authentication status 0xc000006d / substatus 0xc000006a. No unauthorised access was established.

## Evidence and limitations

Original screenshots are retained in the private laboratory archive and are not included in this public documentation edition. Findings describe controlled exercises or third-party intelligence, not production SOC experience.
