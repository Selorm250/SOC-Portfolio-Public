# Project 005 — Suspicious Process and PowerShell Detection

[Portfolio home](../README.md)

## Method

Enabled process creation auditing and PowerShell script block logging; collected events 4688 and 4104 in Wazuh. Used harmless process discovery and hidden-window test commands.

## Findings

Investigated rules 91815 and 91816 (level 4) and generic process creation rule 67027 (level 3). Hidden-window execution was visible in command-line telemetry, not a dedicated malicious execution alert.

## Evidence and limitations

Original screenshots are retained in the private laboratory archive and are not included in this public documentation edition. Findings describe controlled exercises or third-party intelligence, not production SOC experience.
