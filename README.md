# siem-detection-rules

**Ready to use Sigma detection rules, written by a working SIEM detection engineer.**

## Who I am

I am Sagar Kumar, a SIEM detection engineer with 7.5 years of hands on experience writing and tuning detections. This repository is where I share the rules I build.

## What is this and why did I build it

Security teams spend a lot of time writing the same detections again and again, and every SIEM has its own query language. I built this collection in Sigma, an open, vendor neutral format, so that one rule can be converted to Splunk, Microsoft Sentinel, Elastic and more. Instead of starting from a blank page, you start from a working rule and adjust it.

## What you get

| Folder | Rules | Covers |
| --- | --- | --- |
| windows | 10 | Brute force, log clearing, new admins, encoded PowerShell, persistence, ransomware signs |
| linux | 10 | SSH brute force, root logins, cron persistence, reverse shells, credential access |
| saas | 10 | MFA changes, admin roles, API keys, data export, forwarding rules, risky app access |
| network | 10 | Zscaler, Palo Alto and Infoblox rules, plus a correlation rule that links DNS and web activity |

Every rule includes a clear description, likely false positives, a severity level and MITRE ATT&CK tags.

## Why use it

- **Save time.** Start from a working rule, not an empty file.
- **Works with your SIEM.** Sigma converts to many platforms.
- **Easy to understand.** Each rule lists what it detects and what can trigger it by mistake.
- **Mapped to MITRE ATT&CK.** Quickly see which attacker techniques you cover.
- **Includes correlation.** The network folder has a rule that joins two signals, which cuts noise.

## How to use it

1. Install sigma-cli with pip.
2. Pick a rule and convert it to your SIEM query language.
3. Change the field names to match your own logs.
4. Test it, then turn it on.

## A note on field names

The saas and network rules use generic field names. Map them to the real fields in your logs before use.
