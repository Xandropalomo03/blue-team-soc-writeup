---
description: How endpoint, network and firewall logs reach the SIEM.
---

# Log flow and ingestion

The SIEM received data from three sources: the endpoints, the network monitoring and the firewall.

```mermaid
flowchart LR
    EP[Windows endpoints<br/>event logs, Sysmon] -- agent --> M[SIEM manager]
    Z[Zeek on the firewall<br/>JSON logs] -- SCP every minute --> D[Log folder on the SIEM server] --> M
    FW[Firewall<br/>syslog] -- UDP syslog --> R[rsyslog on the SIEM server] --> M
    M --> I[Indexer] --> DB[Dashboard]
```

## 1. Endpoints through the agent

The Wazuh agent runs on the Windows systems (workstation and directory server). It collects:

- Windows Event Logs (Security, System, Application);
- Sysmon events (process activity and network connections);
- audit logs.

The agent registers with the manager and sends its logs encrypted over the standard ports for registration and agent traffic. That is also the only traffic the firewall lets through from the office segment to the SOC segment.

## 2. Network logs from Zeek

Zeek runs as a package on the firewall and listens passively on the office segment's interface. It does not send any packets itself. We switched Zeek to JSON output, so the SIEM can parse every field directly instead of matching text patterns. Among others, Zeek writes:

| Log | Contents |
|---|---|
| `conn.log` | All TCP and UDP connections, with the connection state |
| `dns.log` | DNS queries and answers |
| `ssl.log` | TLS handshakes and certificate validation |
| `http.log` | HTTP sessions |

**Transport.** A cron job on the firewall copies the current logs every minute over SCP to a folder on the SIEM server. It uses key authentication (an ed25519 key pair without a passphrase, needed for automation), so there is no password in a script. The private key never leaves the firewall. The result is at most about a minute of delay between a network event and the alert.

**Ingestion.** The SIEM's log collector watches that folder with the `json` format. A custom Zeek decoder recognises the logs by typical fields and maps them to SIEM fields, so rules can filter on, for example, the connection state.

## 3. Firewall syslog

Zeek only sees connections, not the firewall's decisions. So the firewall also sends its own events to the SIEM server over syslog:

- packet filter events (blocked and allowed connections);
- authentication events;
- system events.

Rsyslog on the SIEM server receives those messages and writes everything from the firewall to a separate log file. The log collector watches that file with the `syslog` format.

## Checking that it works

A log flow that fails silently is more dangerous than no log flow. So after the setup we checked:

- **Permissions:** the log folder must be readable by the SIEM user;
- **Valid JSON:** every line must be a valid JSON object (checked with `jq`);
- **Timestamps:** the time in the events must match the current time;
- **Growth:** a file that does not grow means the transport is not working.

Only then did we test the standard Zeek use cases (DNS queries, a port scan and invalid certificates) to confirm the chain end to end, and build our own rules (see [Detection engineering](detection.md)).
