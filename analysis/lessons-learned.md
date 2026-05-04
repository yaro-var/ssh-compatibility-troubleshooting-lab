# Lessons Learned

## Summary

This lab demonstrated that successful network connectivity does not guarantee successful application-layer communication.

Even though PC1 and R1 were on the same subnet and reachable via IP, SSH access failed due to cryptographic incompatibility between a modern client and a legacy device.

---

## 1. Layered Troubleshooting Matters

This issue was not related to:

- Layer 1 (physical connectivity)
- Layer 2 (switching)
- Layer 3 (IP addressing or routing)

The failure occurred at:

```text
Layer 7 (Application Layer - SSH)
```

Key takeaway:

> Always verify lower layers first, then move up the stack when troubleshooting.

---

## 2. SSH Negotiation Happens in Stages

SSH does not fail randomly. It fails in a predictable sequence of negotiation steps:

1. Key Exchange (KEX)
2. Host Key Authentication
3. MAC (Integrity)

Each error revealed the next incompatibility.

Key takeaway:

> SSH troubleshooting is iterative — fix one stage, then observe the next failure.

---

## 3. Error Messages Are Actionable

Each OpenSSH error directly pointed to the problem:

```text
no matching key exchange method found
no matching host key type found
no matching MAC found
```

Each message also included:

```text
Their offer: ...
```

This made it possible to identify exactly which algorithm needed to be allowed.

Key takeaway:

> Carefully reading CLI error output is one of the most valuable troubleshooting skills.

---

## 4. Modern vs Legacy Compatibility

Modern OpenSSH clients disable older algorithms by default for security reasons.

The Cisco router in this lab only supported:

- SHA1-based key exchange
- `ssh-rsa` host key
- `hmac-sha1` MAC

Key takeaway:

> Legacy infrastructure may require temporary compatibility adjustments on modern clients.

---

## 5. Fixes Must Be Applied Together

Each issue was fixed with a separate SSH option:

```bash
-oKexAlgorithms=+diffie-hellman-group14-sha1
-oHostKeyAlgorithms=+ssh-rsa
-oMACs=+hmac-sha1
```

However, these fixes had to be combined into a single command.

Key takeaway:

> SSH negotiation must succeed at every stage in the same session.

---

## 6. Client-Side vs Server-Side Fixes

The problem was resolved entirely on the client side.

The router configuration did not need to change.

Key takeaway:

> When working with legacy devices, it is often safer to adjust the client temporarily rather than weaken server-side security globally.

---

## 7. Host Key Verification Behavior

On the first successful connection, SSH prompted:

```text
The authenticity of host can't be established
```

After accepting:

```text
Permanently added to known hosts
```

Key takeaway:

> SSH uses host keys to verify identity and prevent man-in-the-middle attacks. This is expected behavior on first connection.

---

## 8. Security Tradeoffs

The algorithms used to establish the connection are considered deprecated:

- SHA1-based hashing
- `ssh-rsa`
- `hmac-sha1`

Key takeaway:

> Compatibility fixes should be temporary. The long-term solution is to upgrade or modernize network devices.

---

## 9. Real-World Relevance

This type of issue can occur in:

- Legacy network environments
- Enterprise environments with mixed hardware generations
- Network support and NOC roles

Key takeaway:

> Understanding protocol negotiation and compatibility is a practical, real-world skill.

---

## Final Takeaway

```text
Successful connectivity does not guarantee protocol compatibility.
```

This lab reinforced the importance of:

- Reading errors carefully
- Understanding protocol behavior
- Troubleshooting methodically
- Knowing when to apply compatibility workarounds