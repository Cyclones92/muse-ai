# How to Run a Post-Quantum Readiness Audit on Your Homelab 🔐⚡

> **Author:** Cyclones92
> **Category:** security
> **Last updated:** 2026-12-06
> **Works with:** Any Linux/Windows hosts you administer — web servers, SSH, VPN, and TLS services in a home or small lab network

## What this does

"Harvest now, decrypt later" means traffic captured today can be read by a future quantum computer — so the useful question for a homelab isn't "am I quantum-proof?" (you're not, and neither is anyone), it's **"which of my connections already negotiate post-quantum key exchange, which are classical-only, and what would I change first?"**

This audit answers that in an afternoon: you inventory your TLS and SSH endpoints, test what key exchange they actually negotiate (not what you *think* they negotiate), and record a simple verdict per host: **PQ-ready**, **classical-only — upgradable**, or **classical-only — vendor's move**. No rip-and-replace, no panic.

## Prerequisites

- Admin access to the hosts you'll test
- A modern OpenSSL (3.5+ reports the negotiated group) on the machine you test *from*
- A spreadsheet or note with one row per host/service — that's the audit record

## Steps

### 1. Inventory first, test second

List every externally or internally exposed encrypted service, one row each:

```text
host            service   endpoint                  why it matters
server1         HTTPS     server1.example.com:443    admin UI / self-hosted apps
server1         SSH       192.0.2.10:22             remote admin
nas1            HTTPS     nas1.example.com:443       file access
router          SSH       192.0.2.1:22               network admin
```

Prioritize by *sensitivity × longevity*: data that must stay secret for 10+ years (backups, documents, credentials in transit) matters more than a session cookie that expires in an hour.

### 2. Test what TLS actually negotiates

```bash
# OpenSSL 3.5+ prints the negotiated key-exchange group:
openssl s_client -connect server1.example.com:443 -tls1_3 </dev/null 2>/dev/null \
  | grep -E "Negotiated TLS|Server Temp Key|Peer signature type"
```

What you're looking for:

- **`X25519MLKEM768`** (or another hybrid ML-KEM group) in the negotiated group → **PQ-ready** for key exchange. This is the hybrid classical + post-quantum exchange modern browsers and servers have begun enabling by default.
- **`X25519` / `secp256r1` alone** → classical-only key exchange.
- **Certificate signature** is a separate line: most certificates are still classical (ECDSA/RSA). That's normal today — record it, don't treat it as a failure. Key exchange is what protects recorded traffic from harvest-now-decrypt-later; certificate migration is a later, CA-driven story.

Test with a modern client too (a current browser's security panel shows the key exchange) — a server can *support* a PQ group that your older test client never offers.

### 3. Test SSH the same way

```bash
ssh -vv -o BatchMode=yes Cyclones92@192.0.2.10 true 2>&1 | grep -i "kex: algorithm"
```

- **`mlkem768x25519-sha256`** or **`sntrup761x25519-sha512`** in the key-exchange line → PQ-ready.
- **`curve25519-sha256` alone** → classical-only. Recent OpenSSH versions support hybrid PQ exchange; if your server is current but the negotiation is classical, check the client's version too — both ends must offer it.

### 4. Record a verdict and a next action per row

| Verdict | Meaning | Typical next action |
|---------|---------|---------------------|
| PQ-ready | Hybrid PQ key exchange negotiated in a real test | None — re-check after major upgrades |
| Classical-only — upgradable | Current software supports PQ but it's not negotiated (old client, disabled group, old TLS library) | Update the lagging side; re-test |
| Classical-only — vendor's move | Firmware/appliance with no PQ support yet | Note it, watch vendor releases, don't expose it beyond the LAN in the meantime |

The audit output is this table with your hosts filled in — that's the whole deliverable.

### 5. Fix the easy upgrades

In practice most "classical-only" results are version problems, not capability problems: an old OpenSSH client on the machine you manage *from*, a stale TLS library, or a service that hasn't been restarted since its package updated (the running process still uses the old library — restart the service after updating, then re-test).

## Verify it worked

1. Every inventory row has a tested (not assumed) key-exchange result and a verdict.
2. Spot-check one "PQ-ready" host from a second client — both should show the hybrid group.
3. After any fix, the re-test output is pasted into the audit note next to the old result, with the date.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `openssl s_client` shows no group line | Your testing machine's OpenSSL is too old to report it — update OpenSSL on the *tester*, or test from a current browser |
| Server supports PQ but never negotiates it | The client didn't offer it, or a middlebox/load balancer terminates TLS with older settings — test the backend directly |
| SSH offers PQ but picks classical | Client preference order — check `KexAlgorithms` on both ends; the first mutually-supported algorithm wins |
| Appliance has no PQ option at all | Correct verdict is "vendor's move" — restrict its exposure and record it; don't invent a fix that doesn't exist |

## Notes

- **Key exchange ≠ signatures ≠ symmetric crypto.** AES-256 and ChaCha20 are not meaningfully threatened; certificates remain classical almost everywhere for now. The audit that matters today is about key exchange on recorded traffic.
- **Re-run after big upgrades.** A new OS, OpenSSH, or TLS library version can flip a host either way. A yearly re-audit (and after major upgrades) is plenty for a homelab.
- **Don't chase 100%.** A PQ-ready result on your sensitive, long-lived services is a genuinely good end state for now. The long tail of appliances will follow their vendors.
- All hostnames, IPs, and usernames in this guide are examples: `server1.example.com`, `192.0.2.10`, `Cyclones92`.
