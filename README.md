# SSH Compatibility Troubleshooting Lab

## Overview

This lab demonstrates troubleshooting an SSH connection failure between a modern Windows OpenSSH client and a legacy Cisco router.

PC1 and R1 are on the same local subnet, and basic IP connectivity is functional. However, SSH fails because the modern OpenSSH client rejects the legacy cryptographic algorithms supported by the Cisco router.

The issue is resolved by identifying and enabling compatible SSH algorithms during the connection process.

---

## Topology

![Topology Diagram](topology/topology-diagram.png)

```text
PC1 ----- SW1 ----- R1
```

| Device | Role | IP Address |
|--------|------|-----------|
| PC1    | Windows SSH Client | 10.0.0.1 |
| SW1    | Layer 2 Switch     | N/A |
| R1     | Cisco Router (SSH Server) | 10.0.0.62 |

SW1 operates purely at Layer 2 and does not require an IP address or default gateway for this scenario. PC1 and R1 communicate directly within the same subnet.

### Physical Lab Setup

This lab was reproduced using a physical Cisco router, Cisco switch, and a Windows laptop acting as the modern SSH client. The scenario demonstrates how newer OpenSSH clients may fail to connect to older Cisco devices until compatible key exchange, host key, and MAC algorithms are explicitly allowed.

![Physical Lab Setup](topology/physical-lab-photo.jpg)

---

## Lab Objective

Determine why SSH fails between PC1 and R1 despite working Layer 1–3 connectivity, and restore SSH access by resolving negotiation mismatches.

---

## Baseline Verification

Before troubleshooting SSH:

- PC1 can reach R1
- PC1 and R1 are on the same local subnet
- R1 interface is up/up
- No routing is required

This confirms the issue exists at the **SSH negotiation layer**, not the network layer.

---

## Problem

Initial SSH attempt:

```bash
ssh -l admin 10.0.0.62
```

Error:

```text
Unable to negotiate with 10.0.0.62 port 22: no matching key exchange method found.
Their offer: diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1
```

---

## Troubleshooting Process

SSH negotiation occurs in stages. Each error revealed the next incompatibility.

---

### Step 1: Key Exchange (KEX) Mismatch

The router only supports legacy SHA1-based key exchange algorithms:

```text
diffie-hellman-group-exchange-sha1
diffie-hellman-group14-sha1
diffie-hellman-group1-sha1
```

Modern OpenSSH rejects these by default.

**Fix:**

```bash
-oKexAlgorithms=+diffie-hellman-group14-sha1
```

---

### Step 2: Host Key Algorithm Mismatch

New error:

```text
no matching host key type found. Their offer: ssh-rsa
```

The router only supports the legacy `ssh-rsa` host key.

**Fix:**

```bash
-oHostKeyAlgorithms=+ssh-rsa
```

---

### Step 3: MAC Algorithm Mismatch

New error:

```text
no matching MAC found. Their offer: hmac-sha1,hmac-sha1-96
```

The router only supports SHA1-based MAC algorithms.

**Fix:**

```bash
-oMACs=+hmac-sha1
```

---

## Final Working Command

```bash
ssh -l admin 10.0.0.62 -oKexAlgorithms=+diffie-hellman-group14-sha1 -oHostKeyAlgorithms=+ssh-rsa -oMACs=+hmac-sha1
```

---

## Result

SSH negotiation succeeded after allowing compatible algorithms. The client successfully authenticated and gained privileged CLI access to R1.

---

## Evidence

```text
C:\Users\ygvar>ssh -l admin 10.0.0.62
Unable to negotiate with 10.0.0.62 port 22: no matching key exchange method found. Their offer: diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1

C:\Users\ygvar>ssh -l admin 10.0.0.62 -oKexAlgorithms=+diffie-hellman-group14-sha1
Unable to negotiate with 10.0.0.62 port 22: no matching host key type found. Their offer: ssh-rsa

C:\Users\ygvar>ssh -l admin 10.0.0.62 -oKexAlgorithms=+diffie-hellman-group14-sha1 -oHostKeyAlgorithms=+ssh-rsa
Unable to negotiate with 10.0.0.62 port 22: no matching MAC found. Their offer: hmac-sha1,hmac-sha1-96

C:\Users\ygvar>ssh -l admin 10.0.0.62 -oKexAlgorithms=+diffie-hellman-group14-sha1 -oHostKeyAlgorithms=+ssh-rsa -oMACs=+hmac-sha1
The authenticity of host '10.0.0.62 (10.0.0.62)' can't be established.
RSA key fingerprint is SHA256:m0644DAimJEV6WS1/gupqFzEzg82SlHIqdVoofMOK7M.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes

(admin@10.0.0.62) Password:

R1>en
Password:
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   10.0.0.62       YES manual up                    up

R1#show ip ssh
SSH Enabled - version 2.0
Hostkey Algorithms: ssh-rsa
MAC Algorithms: hmac-sha1,hmac-sha1-96
[output truncated]
```

---

## Explanation

The failure was not caused by connectivity issues. PC1 could successfully reach R1 at Layer 3, confirming the issue existed at the SSH negotiation layer.

SSH requires the client and server to agree on:

1. Key Exchange algorithm
2. Host Key algorithm
3. MAC algorithm

The legacy Cisco router only supported outdated algorithms, which modern OpenSSH clients disable by default.

By explicitly allowing compatible algorithms, the client and router successfully completed negotiation.

---

## Root Cause

The root cause was a cryptographic compatibility mismatch between a modern OpenSSH client and a legacy Cisco SSH implementation that only supported deprecated algorithms.

---

## Security Note

The following algorithms are deprecated and insecure:

- diffie-hellman-group14-sha1
- ssh-rsa
- hmac-sha1

These were used only for compatibility in a lab environment.

The proper long-term solution is to upgrade the device or enable modern cryptographic support.

---

## Skills Demonstrated

- SSH troubleshooting methodology
- Interpreting OpenSSH error output
- Understanding SSH negotiation stages
- Legacy system compatibility handling
- Layered network troubleshooting (L1–L7)
- Security awareness and tradeoffs

---

## Key Takeaways

- Successful IP connectivity does not guarantee SSH success
- SSH failures can occur at the negotiation stage
- Each error message reveals the next incompatibility
- Fixes must be applied cumulatively in a single command
- The solution was applied on the client side, not the router