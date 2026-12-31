# GridRunner

**A single-binary Go replacement for DataLoad — built for Oracle EBS, legacy Forms, and security-hardened enterprise environments.**

Developed by [Ironworks Cyber](https://ironworkscyber.com/gridrunner) (Abernathy Family Investment and Management LLC).

---

## Why GridRunner?

Legacy data-loading tools often bundle end-of-life runtimes (like legacy PHP) that trigger alerts in **Microsoft Defender for Endpoint (MDE)**, **ACAS/Tenable**, **Trellix**, and **WDAC**.

**GridRunner** is a clean-room replacement compiled into a single static **Go** executable:

* **No bundled runtimes:** Zero PHP, zero Python, and no external framework dependencies.
* **Zero telemetry / air-gap friendly:** No outbound network calls, no background services, and portable execution (no admin rights required).
* **Text `.dld` compatibility:** Import existing plain-text, tab-delimited DataLoad macro sheets without rebuilding templates from scratch. Legacy binary `.dld` workbooks must be converted first.
* **Release verification:** SHA-256 checksums are published for the Community v1.1.0 downloads. Its Windows installer contains an Authenticode signature and timestamp; the standalone Windows binary is unsigned. Review the [verification instructions](https://ironworkscyber.com/gridrunner/docs/#verification) for each exact artifact.

---

## Editions & Pricing

| Edition | Price | Details |
| :--- | :--- | :--- |
| **Community** | **Free** | Simulator dry-run and CSV/TSV/plain-text DLD/JSON workflows, capped at **25 rows** per load. Built for compatibility testing and security reviews. |
| **Standard** | **$349 / user / year** | Adds live desktop input on supported backends, XLSX import/export, and a 10,000-row safety cap. |
| **Ultimate** | **$499 / user / year** | Everything in Standard, plus Windows UI Automation and automated verification retries. |

*Download and licensing:* [https://ironworkscyber.com/gridrunner](https://ironworkscyber.com/gridrunner)

**Check before migrating:** The [free DLD Compatibility Checker](https://ironworkscyber.com/dld-checker/) statically inspects plain-text, tab-delimited `.dld` files (up to 10 MiB) locally in your browser—no upload or account required. Results cover GridRunner parsing, safety limits, and edition requirements; they do not verify target-application behavior, screen layout, permissions, or timing.

---

## Quick Start

1. Download the latest **GridRunner Community Edition** binary from [ironworkscyber.com/gridrunner](https://ironworkscyber.com/gridrunner).
2. Verify the SHA-256 checksum against the published hash:
   ```powershell
   Get-FileHash .\gridrunner.exe -Algorithm SHA256
   ```
3. Run the executable directly (portable mode — no installer or admin elevation needed).
4. Import an existing text `.dld` file or build a new load sheet, and simulate your test batch (up to 25 rows in Community Edition).

---

## Security & Compliance Posture
    
Outbound Network Traffic: None (zero telemetry, offline/air-gap ready)

External Runtime Dependencies: None (statically compiled Go binary)

Admin Rights Required: No

Checksums: Published per release on ironworkscyber.com/gridrunner

---

## Feedback & Bug Reports

Running Oracle EBS 12.1/12.2, SAP GUI, or web-form loads? Open an Issue in this repository for .dld import edge cases, UI timing quirks, or feature requests.

For commercial licensing, multi-seat inquiries, or documentation packets, visit [https://ironworkscyber.com](https://ironworkscyber.com).
