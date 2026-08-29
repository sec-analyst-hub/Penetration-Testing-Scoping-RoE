# 🛡️ Cybersecurity Assessment: Pre-Engagement Scoping & Rules of Engagement (RoE)

## 📌 Context & Hands-on Experience
This project was completed as part of my practical lab training in the **[Cisco Networking Academy (NetAcad) - Ethical Hacker](https://www.netacad.com/launch?id=8d2ac2e0-9255-4369-888c-4cc08f13c99e&tab=curriculum&view=27249b15-2b6f-5ed6-b35d-64f2214e567a)** program. 

Rather than working solely with theoretical concepts, I analyzed a realistic enterprise security auditing scenario featuring **Protego Security Solutions** evaluating the operational infrastructure of **Nexus Plaza** (a retail & logistics enterprise).

My core objective was to translate real business risks (e.g., operational downtime and supply-chain disruption caused by ransomware attacks) into precise technical assessment boundaries and a legally binding **Rules of Engagement (RoE)** framework.

---

## 🛠️ Key Skills Practiced & Demonstrated
* **Client Scoping & Business Alignment:** Analyzed stakeholder interviews (CEO & IT Director) to align security goals with business protection priorities.
* **Boundary Validation & Target Identification:** Defined clear **In-Scope** assets (Operations/Logistics clusters, internal SQL databases, warehouse workstations) versus **Out-of-Scope** targets (Amazon-hosted cloud web servers).
* **Operational Safety Controls:** Enforced strict safety protocols, including testing against mirror/test database environments instead of live production databases and limiting Denial-of-Service (DoS) tests to strict off-peak hours (Fri–Sun, 2:00 AM – 6:00 AM).
* **Enterprise Documentation:** Developed a clean, professional Scoping Report and RoE Matrix suitable for executive review.

---

## ⚙️ Rules of Engagement (RoE) Overview

| Parameter | Specification & Operational Limits |
| :--- | :--- |
| **Client / Provider** | Nexus Plaza / Protego Security Solutions |
| **Testing Duration** | Three (3) Weeks |
| **Originating Network** | Dedicated Isolated VLAN within IT Department |
| **Allowed Activities** | Internal network evaluation, warehouse workstation pivot testing, mirror database assessment |
| **Strictly Disallowed** | Social Engineering against staff, DoS during business hours, testing production databases |
| **Communication Plan** | Weekly progress syncs & final penetration testing report delivery |

---

## 📄 Deliverables Included
* 📁 **`Nexus_Plaza_Scope_and_RoE.pdf`**: Formatted corporate PDF containing the full Scope Questionnaire, assessment boundaries, and complete RoE Matrix.
