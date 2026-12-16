# Security Policy

## Overview & Repository Scope

**ElyonX** is a real-time Intelligent Mixing System (IMS) published under a **Source-Available, View-Only License** (`LICENSE`) for portfolio, academic, and technical evaluation purposes. Because this repository contains source code for a non-production preview (`v1.0.0-beta.1`) and excludes proprietary trained model weights and production DSP configurations, formal vulnerability bounties are not offered; however, responsible security disclosures are appreciated.

---

## Supported Versions

Only the current pre-release snapshot is actively maintained for architectural and dependency review:

| Version | Status | Security Updates |
| :--- | :--- | :--- |
| `v1.0.0-beta.1` | Pre-release (Preview) | Monitored for critical dependency advisories |
| `< 1.0.0-beta.1` | Unsupported | No |

---

## Reporting a Vulnerability

If you identify a security issue in the **ElyonX** backend inference server, WebSocket transport layer, or Windows client application:

1. **Do not open a public GitHub Issue** containing exploit details or proof-of-concept payloads.
2. **Use GitHub Private Vulnerability Reporting** (under the **Security** tab -> **Advisories** -> **Report a vulnerability**) or contact the maintainer directly via GitHub profile links.
3. Include the following details in your report:
   * Affected component (e.g., `FastAPI` WebSocket handler, `PyTorch` inference pipeline, or `React Native Windows` client).
   * Steps to reproduce or architectural impact analysis.
   * Suggested remediation, if applicable.

You can expect an acknowledgment within **5 business days**.

---

## Security & Intellectual Property Boundaries

* **No Production Credentials or Model Weights:** API keys, signing secrets, production audio calibration profiles, and trained `.pt`/`.pth` model weights are excluded from version control.
* **Authorized Testing Only:** Any security review must remain strictly passive (static code inspection). Unauthorized network scanning, automated fuzzing, or unauthorized redistribution of source code remains prohibited under [`LICENSE`](./LICENSE).
