# Project 003 — Brute-Force Detection

[Portfolio home](../README.md)

## Method

Compared controlled authentication failure tests against Wazuh correlation rule 60204. Reviewed the configured frequency of 8 and timeframe of 240 seconds.

## Findings

Five failures in 73 seconds did not produce the correlation alert; a later test of 11 failures in 182 seconds produced one level-10 correlation alert. Local simulation only; exact minimum triggering count was not independently tested.

## Evidence and limitations

Original screenshots are retained in the private laboratory archive and are not included in this public documentation edition. Findings describe controlled exercises or third-party intelligence, not production SOC experience.
