# GridRunner

**A single-binary Go replacement for DataLoad — built for Oracle EBS, legacy Forms, and security-hardened enterprise environments.**

Developed by [Ironworks Cyber](https://ironworkscyber.com/gridrunner) (Abernathy Family Investment and Management LLC).

---

## Why GridRunner?

Legacy data-loading tools often bundle end-of-life runtimes (like legacy PHP) that trigger alerts in **Microsoft Defender for Endpoint (MDE)**, **ACAS/Tenable**, **Trellix**, and **WDAC**.

**GridRunner** is a clean-room replacement compiled into a single static **Go** executable:

* **No bundled runtimes:** Zero PHP, zero Python, and no external framework dependencies.
* **Zero telemetry / air-gap friendly:** No outbound network calls, no background services, and portable execution (no admin rights required).
* **Drop-in `.dld` compatibility:** Import your existing DataLoad `.dld` macro sheets natively without rebuilding templates from scratch.
* **Verifiable builds:** SHA-256 checksums published with every release *(Authenticode code signing under the LLC is in progress)*.

---

## Editions & Pricing

| Edition | Price | Details |
| :--- | :--- | :--- |
| **Community** | **Free** | Full Standard feature set, capped at **25 rows** per load. Built for compatibility testing and security reviews. |
| **Standard** | **$349 / user / year** | Unlimited rows, 12-month term. |
| **Ultimate** | **$599 / user / year** | Unlimited rows, full feature suite, 12-month term. |

*Download and licensing:* [https://ironworkscyber.com/gridrunner](https://ironworkscyber.com/gridrunner)

---

## Quick Start

1. Download the latest **GridRunner Community Edition** binary from [ironworkscyber.com/gridrunner](https://ironworkscyber.com/gridrunner).
2. Verify the SHA-256 checksum against the published hash:
   ```powershell
   Get-FileHash .\gridrunner.exe -Algorithm SHA256
