<div align="center">

# Alert Triage Console

**An interactive browser tool for practising triage: read a simulated alert, decide whether to escalate, monitor or close it, and compare your call with the original investigation**

![HTML](https://img.shields.io/badge/HTML-JavaScript-E34F26?style=for-the-badge&logo=javascript&logoColor=white)
![Style](https://img.shields.io/badge/Style-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Data](https://img.shields.io/badge/Data-Simulated-6A5ACD?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Alert_Triage-A22846?style=for-the-badge)
![Runs](https://img.shields.io/badge/Runs-In_the_Browser-1F3A5F?style=for-the-badge&logo=googlechrome&logoColor=white)

---

</div>

## What It Does

**Triage tab.** A search bar filters 12 simulated events with Splunk-style queries such as `severity=critical`, `host=core-network` or `| stats count by severity`. Pick an event, choose **escalate**, **monitor** or **close**, and the console scores your call against the verdict recorded in the original investigation.

**Live log stream tab.** A `tail -f /var/log/auth.log` view that streams simulated lines from a lab Ubuntu host: SSH failures, sudo use, UFW blocks, Wazuh rules and Splunk searches.

The events come from investigations elsewhere in my portfolio, including the [SOC114 phishing case](https://github.com/ugartificalg8djpg/SOC114-Phishing-Malware-Containment), a brute force against a web admin account and an ICMP flood.

---

## Try It

▶️ **[Open it on my portfolio](https://ugartificalg8djpg.github.io/)** (Alert Triage Console button), or download [`index.html`](./index.html) and open it in any browser. It's a single file with no build step.

---

## How It's Built

- One self-contained `index.html`: markup, styles and script in a single file
- Tailwind CSS via CDN, with colours defined as CSS custom properties
- Vanilla JavaScript: a small query parser for the search bar, a scoring model for verdicts, and a timed generator for the log stream

---

## How This Relates to IT Support

Every queue comes down to the same decision: what needs escalating now, what to keep an eye on and what can be closed. This tool practises that call and explains the reasoning behind each answer.

---

## Skills Demonstrated

![Skill](https://img.shields.io/badge/Alert_Triage-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Splunk--style_Queries-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Log_Analysis-informational?style=flat-square)
![Skill](https://img.shields.io/badge/JavaScript-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Front--end_Build-informational?style=flat-square)

---

<div align="center">

Part of my portfolio: **[ugartificalg8djpg.github.io](https://ugartificalg8djpg.github.io/)**

</div>
