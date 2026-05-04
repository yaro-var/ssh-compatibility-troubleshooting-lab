# Failure Breakdown

## Summary

PC1 was able to reach R1 on the local subnet, but SSH access failed during negotiation.

The issue was not caused by IP addressing, switching, routing, or authentication. The failure occurred because the modern Windows OpenSSH client rejected the legacy SSH algorithms offered by the Cisco router.

---

## Topology Context

```text
PC1 ----- SW1 ----- R1
```

| Device | Role | IP Address |
|--------|------|------------|
| PC1 | Windows OpenSSH Client | 10.0.0.1 |
| SW1 | Layer 2 Switch | N/A |
| R1 | Cisco Router / SSH Server | 10.0.0.62 |

PC1 and R1 are on the same subnet:

```text
10.0.0.0/26
```

Because PC1 and R1 are on the same subnet, no routing was required for PC1 to reach R1.

---

## Failure 1: Key Exchange Algorithm Mismatch

### Command

```bash
ssh -l admin 10.0.0.62
```

### Error

```text
Unable to negotiate with 10.0.0.62 port 22: no matching key exchange method found.
Their offer: diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1
```

### What This Means

The SSH client and router could not agree on a Key Exchange algorithm.

Key Exchange is used at the beginning of the SSH session to securely create shared session keys.

The router only offered legacy SHA1-based algorithms, and the modern OpenSSH client rejected them by default.

### Fix

```bash
-oKexAlgorithms=+diffie-hellman-group14-sha1
```

This allowed the client to use one compatible KEX algorithm offered by the router.

---

## Failure 2: Host Key Algorithm Mismatch

### Command

```bash
ssh -l admin 10.0.0.62 -oKexAlgorithms=+diffie-hellman-group14-sha1
```

### Error

```text
Unable to negotiate with 10.0.0.62 port 22: no matching host key type found.
Their offer: ssh-rsa
```

### What This Means

After the KEX mismatch was resolved, SSH negotiation moved to the host key stage.

The host key is used by the router to prove its identity to the client.

The router only offered the legacy `ssh-rsa` host key algorithm, which the modern OpenSSH client rejected by default.

### Fix

```bash
-oHostKeyAlgorithms=+ssh-rsa
```

This allowed the client to accept the router's legacy RSA host key algorithm for this session.

---

## Failure 3: MAC Algorithm Mismatch

### Command

```bash
ssh -l admin 10.0.0.62 -oKexAlgorithms=+diffie-hellman-group14-sha1 -oHostKeyAlgorithms=+ssh-rsa
```

### Error

```text
Unable to negotiate with 10.0.0.62 port 22: no matching MAC found.
Their offer: hmac-sha1,hmac-sha1-96
```

### What This Means

After the KEX and host key mismatches were resolved, SSH negotiation moved to MAC selection.

MAC stands for Message Authentication Code.

The MAC algorithm verifies the integrity of SSH packets and helps confirm that traffic was not modified in transit.

The router only offered older SHA1-based MAC algorithms, and the modern OpenSSH client rejected them by default.

### Fix

```bash
-oMACs=+hmac-sha1
```

This allowed the client to use one compatible MAC algorithm offered by the router.

---

## Final Working Command

```bash
ssh -l admin 10.0.0.62 -oKexAlgorithms=+diffie-hellman-group14-sha1 -oHostKeyAlgorithms=+ssh-rsa -oMACs=+hmac-sha1
```

---

## Final Result

After all three compatibility options were added to the same SSH command, the SSH session succeeded.

The client reached the router authentication prompt and successfully logged into R1.

```text
(admin@10.0.0.62) Password:

R1>en
Password:
R1#
```

---

## Important Note

Each option fixed a separate negotiation issue.

The options had to be used together in the same SSH command. Using only the final option would not have worked because the connection still needed to pass the earlier KEX and Host Key negotiation stages.

---

## Root Cause

The root cause was an SSH cryptographic compatibility mismatch between:

- A modern Windows OpenSSH client
- A legacy Cisco router SSH implementation

The router supported older algorithms that are disabled by default on modern SSH clients.

---

## Resolution Type

The resolution was applied on the client side by temporarily allowing legacy algorithms for this specific SSH session.

No router configuration change was required to complete the connection.

---

## Security Consideration

The following algorithms are legacy and should not be used as a preferred production standard:

- `diffie-hellman-group14-sha1`
- `ssh-rsa`
- `hmac-sha1`

This solution should be treated as a compatibility workaround.

The preferred long-term fix is to upgrade or reconfigure the device to support modern SSH algorithms.