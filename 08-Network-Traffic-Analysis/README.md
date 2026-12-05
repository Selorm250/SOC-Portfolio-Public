# Project 008 — Network Traffic Analysis Using Wireshark

[Portfolio home](../README.md)

## Method

Captured controlled ICMP, TCP, HTTP and TLS 1.3 traffic on a host-only network. Examined packet headers, handshakes and TCP streams.

## Findings

Five ICMP requests and replies; no observed loss in this sample. HTTP GET and 200 OK were visible. TLS capture contained 42 packets across two TCP connections. Certificate validation was bypassed for the lab; trusted authentication was not tested.

## Evidence and limitations

Original screenshots are retained in the private laboratory archive and are not included in this public documentation edition. Findings describe controlled exercises or third-party intelligence, not production SOC experience.
