# Practical Security Observation: Contact-Vector Phishing via Compromised Telegram Account

**Author:** Venkat Kannan
**Type:** telegram-account-takeover-phishing-analysis — real-world case encountered and analyzed
**Category:** Social Engineering · Account Takeover · Messaging Platform Abuse
**Status:** Documented and analyzed; no interaction made with malicious infrastructure

---

## Overview

Most people would have seen a message like this from a known contact, felt a moment of doubt, and moved on. This write-up takes it a step further: an unsolicited link arrived from a saved contact's Telegram account, and rather than dismiss it, the surrounding signals — a "joined Telegram" notification, message timing, and the account's later disappearance — were pieced together to reconstruct what actually happened.

The message did not come from a spoofed display name. It came from a **genuine account belonging to that contact that had been briefly taken over**, used to deliver a phishing lure, and then deleted. This document walks through the observed indicators, the mechanism that makes this kind of attack effective, and the practical mitigations that would have prevented it — reflecting the kind of applied, detail-first thinking that carries over directly into infrastructure and security operations work.
![Telegram Joining Notification](images/TG1.jpg)


---

## 1. Background

Messaging-platform phishing that appears to originate from a trusted contact is significantly more effective than phishing from an unknown sender, because the recipient's trust is transferred from the platform to the relationship. This class of attack does not require the attacker to "fake" a name — it typically relies on **temporary control of the victim's phone number or session**, since most messaging platforms (including Telegram) resolve contact names locally from the recipient's own address book, matched against the sender's registered phone number. If the number itself is compromised, the resulting message is functionally indistinguishable from a legitimate one at the UI level.

---

## 2. Observed Evidence

| Field | Value |
|---|---|
| Platform | Telegram |
| Event 1 | Contact's number shows a first-time **"joined Telegram"** notification |
| Event 2 | Phishing message received from the same contact shortly after |
| Message content | *"Hi, I saw your picture on this website."* + shortened/subdomain link |
| Link domain | `7707.eu.cc` (path redacted in this write-up; full value logged separately as an IOC) |
| Account status at time of review | Displayed as **"Deleted Account"** |
| Screenshot | See `evidence/telegram-notification.png` in this repository |

![Telegram Live sceanrio Phishing ](images/TG2.jpg)

> **Note on evidence handling:** No interaction was made with the link (no click, no page load). Analysis in this document is based solely on domain-level review, not on visiting the destination page.

---

## 3. Technical Analysis: How the Chain Works

```mermaid
flowchart TD
    A[Attacker obtains temporary access<br/>to victim's phone number] --> B[Attacker registers a new<br/>Telegram account using that number]
    B --> C[Telegram matches the number against<br/>the contact lists of everyone who has it saved]
    C --> D["'Contact Name joined Telegram'<br/>notification appears for recipients"]
    D --> E[Attacker sends a phishing link<br/>to the contact list at scale]
    E --> F[Attacker deletes the account<br/>after delivery]
    F --> G["Prior messages now display as<br/>'Deleted Account'"]

    style A fill:#233047,color:#fff
    style B fill:#233047,color:#fff
    style C fill:#2d3a52,color:#fff
    style D fill:#2d3a52,color:#fff
    style E fill:#233047,color:#fff
    style F fill:#233047,color:#fff
    style G fill:#2d3a52,color:#fff
```

### 3.1 Why the sender name looked legitimate
Telegram does not transmit a "display name" chosen by the sender to contacts who already have that number saved — it renders **your own saved contact name** for any account tied to that number. This means the only way the message can carry a real contact's name is if the message truly came from an account tied to that contact's real phone number.

### 3.2 Why a "joined Telegram" notification preceded it
This notification only fires on **first-time registration** of a number on the platform. Its presence indicates the number was not previously associated with a Telegram account — consistent with an attacker registering fresh access rather than hijacking an already-active session.

### 3.3 Why the account later showed as deleted
"Deleted Account" is a platform-rendered label applied retroactively once an account ceases to exist — it is not text the sender controls. Two explanations are consistent with the evidence:
- The attacker deleted the account after distribution, to limit the ability of recipients to report or trace it.
- The legitimate owner regained access and removed the account after discovering unauthorized activity.

---

## 4. Indicators of Compromise (IOC)

| Type | Value | Notes |
|---|---|---|
| Domain | `7707.eu.cc` | Free/low-cost subdomain registration service |
| Delivery vector | Telegram direct message | Sent from a contact-linked number |
| Lure theme | "I saw your picture on this website" | Curiosity/urgency-based social engineering |
| Behavioral pattern | Register → mass-message → delete | Consistent with disposable phishing infrastructure |

![Phishing URL result by Virustotal ](images/TG3.jpg)


**Infrastructure context:** Free subdomain/domain services have a long-documented history of abuse in phishing campaigns. Historical research on comparable free subdomain services found that <cite index="6-3,6-6">phishing gangs frequently abuse free subdomain services and are just as likely to register new domains as to compromise existing ones, with roughly a quarter of observed phishing domains found to be registered specifically for malicious purposes</cite>. This pattern — low-cost, disposable, hard-to-attribute infrastructure — is consistent with what was observed here.

![Phishing URL result ](images/TG4.jpg)

---

## 5. Detection Guidance

Signals that should raise suspicion even when a message appears to come from a known contact:

- A "joined [platform]" notification immediately followed by an unusual or urgent message from that same contact.
- Curiosity-based lures ("I saw your photo/video on...") paired with a shortened or unfamiliar domain.
- Free or low-reputation TLDs / subdomain services in the link.
- The sending account becoming unavailable ("Deleted Account") shortly after sending.

![Telegram URL Result ](images/TG5.jpg)
---

## 6. Mitigation Recommendations

**For recipients:**
- Do not click links from unexpected or unusually urgent messages, even from trusted contacts.
- Verify through a separate, out-of-band channel (a phone call) before acting on the message.
- Report and block the sending account.

**For the account owner (if their own number is affected):**
- Enable **Two-Step Verification** on Telegram (Settings → Privacy and Security), which requires a password in addition to the SMS OTP — this alone prevents most number-based takeovers.
Telegram > Settings > Privacy & Security > Two step verification

- Review and revoke unrecognized **active sessions**.
Telegram > Settings > Privacy & Security > Active Session

![Telegram 2-step-verification](images/TG6.jpg)

- Contact the mobile carrier to add a **port-out PIN** or equivalent protection against SIM swapping / number porting.

**General platform hygiene:**
- Treat SMS-OTP-only authentication as a single point of failure; add a secondary factor wherever supported.
- Periodically audit active sessions across all messaging platforms.

---

## 7. Takeaway

This case is a practical illustration of how account-level compromise — not visual spoofing — is what makes contact-based phishing so effective. The attack chain observed here (rapid registration, mass distribution, self-deletion) suggests an optimization for reach and low attribution risk over persistence. Enabling secondary authentication (such as Two-Step Verification) remains the single most effective control against this specific attack pattern, since it removes SMS OTP as a sufficient credential on its own.

Beyond the technical breakdown, this reflects a habit worth building in any infrastructure or security-adjacent role: treating small inconsistencies — an unexpected notification, an odd link, an account that vanishes — as worth investigating rather than dismissing. That instinct, applied consistently, is what turns a routine day into an early catch.

---

## References

- MITRE ATT&CK — Phishing (T1566): https://attack.mitre.org/techniques/T1566/
- MITRE ATT&CK — Establish Accounts (T1585): https://attack.mitre.org/techniques/T1585/
- Historical research on free-domain/subdomain abuse in phishing campaigns (APWG-referenced study, eWeek, 2011): https://www.eweek.com/security/cyber-criminals-register-free-domains-and-subdomains-for-phishing-attacks/

---

## Disclaimer

This document is published for defensive security awareness purposes only. It does not contain, and will not be updated to contain, functional exploit code, phishing kit content, or any material that facilitates replication of the attack. Personally identifying details of the affected individual have been redacted or generalized.
