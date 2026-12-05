# Project 004 — File Integrity Monitoring

[Portfolio home](../README.md)

## Method

Configured real-time monitoring of a dedicated Windows lab directory. Created, modified and deleted a synthetic test file; compared independent SHA-256 hashes with Wazuh evidence.

## Findings

All three controlled scenarios were detected. File size changed from 41 to 83 bytes. Rules 554 and 550 supported creation and modification analysis. No general detection accuracy or reliable latency was established.

## Evidence and limitations

Original screenshots are retained in the private laboratory archive and are not included in this public documentation edition. Findings describe controlled exercises or third-party intelligence, not production SOC experience.
