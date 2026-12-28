# RW-01 — Windows Endpoint Security & Browser Redirection

**Type:** Real-world personal endpoint case study (self-directed, AI-assisted troubleshooting)  
**Date:** December 2026  
**Scope:** Authorized personal Windows 11 endpoint and Microsoft Edge  
**Outcome:** Browser redirection remediated; targeted post-remediation audit PASS; root cause not conclusively established.

## Executive summary

Unexpected web-search redirection and inconsistent browser search-provider entries triggered an investigation of unwanted software and endpoint protection. The owner performed the Windows and browser actions, reviewed screenshots and returned PowerShell diagnostic results with AI-assisted guidance. This was a genuine personal-device incident, not a staged lab, employer/client incident, or enterprise SOC engagement.

The investigation identified seven search-engine entries referencing an unexpected domain, a potentially unwanted application (PUA) detection on a previously downloaded installer, and six automatically starting services associated with a third-party security bundle. The bundle was removed using the standard application uninstaller; the flagged installer was quarantined; affected search entries were removed and a known Google search template restored. A subsequent antivirus transition was separately justified by an expired third-party trial. A targeted final audit passed all ten planned checks.

## Scope and safety boundaries

- Inspect the endpoint and browser using read-only queries first.
- Preserve relevant private evidence before remediation where practical; do not run the flagged installer, revisit the suspicious domain or disable protections to inspect it.
- Remove only investigated, unnecessary components using standard uninstall and security interfaces. Preserve unrelated applications, data and work projects.
- Treat the findings as limited to the queried configuration, services, registered applications and identified file. No full forensic image, packet capture, comprehensive persistence hunt, or credential-compromise assessment was performed.

## Investigation and evidence

| Finding | Observation | Interpretation / limit |
|---|---|---|
| Browser configuration | Seven entries pointed to an unexpected domain; another unknown entry redirected toward Yahoo; provider names were inconsistent. | Strong evidence of altered search settings; exact process responsible was not established. |
| Extensions and policy | No suspicious active extension or administrative Edge policy was visible in the inspected settings. | Does not rule out other profiles or mechanisms. |
| Historical records | Thirteen Reliability Monitor records on the relevant day included two faults in an installer-related temporary process. | Confirms recorded execution/failure of that process, not its intent or a causal link to the browser change. |
| Application inventory | A third-party security product was registered; the user did not recall intentionally installing it. Six associated Windows services reported Running / Auto. | Supports investigating unexpectedly installed software. |
| Network configuration | DNS server addresses were inspected. | No evidence establishing unauthorized DNS replacement in this query; filtering or other mechanisms were not excluded. |
| Microsoft Defender | A full scan initially returned no detections by owner report. Windows Security later reported a Low-severity PUA detection on the downloaded installer. | PUA detection was confirmed; not proof of destructive malware or credential theft. |
| File identification | File timestamps, SHA-256 and Authenticode status were collected without executing the file; signature status was Valid. | Signature does not establish safety; no exact download origin or exact-hash external comparison was recovered. Identifying details are intentionally withheld. |

An external analysis of a different installer sample described third-party offer bundling. This was used only as supporting context; the hashes differed, so its observed behavior was not attributed to the local file.

## Root cause analysis

**Leading hypothesis:** unwanted third-party software may have arrived during an installer-related software-bundling event and may have contributed to browser changes. Temporal correlation, the unwanted installer detection and associated software inventory support investigation of that hypothesis.

**Not proven:** which installer or process wrote the browser settings, whether the third-party security bundle caused the redirection, whether unrelated software was involved, or whether any sensitive information was accessed. A definitive attribution would require stronger evidence than the available records.

## Remediation and recovery

1. Remove the investigated, unnecessary third-party security product through Windows Installed apps; restart and repeat the targeted service query. Result: six matching services reduced to zero.
2. Capture metadata of the detected installer, then quarantine it through Windows Security; do not restore or allow the file.
3. Create a clean browser search provider using a known Google search template, set it as default, and remove the seven suspicious entries and additional unknown redirect. Leave non-removable integrated entries alone rather than forcing deletion.
4. Test browser searches using a non-sensitive query. The owner confirmed expected Google search behavior and reported satisfactory post-restart checks.
5. Separately review the expired third-party antivirus trial. Confirm Defender is already in active mode before removing redundant antivirus and web-advisor applications through Windows settings. Reverify protection and targeted application/service inventory after restart. The expired trial was not classified as malware.

No OS reset, broad debloating, manual registry edits, destructive service deletion or protection bypass was needed.

## PowerShell methods

The following are **sanitized, illustrative forms** of read-only commands used in the investigation. They are not raw transcripts and do not reproduce private values. Run only on an authorized endpoint; permissions can vary. Review output locally before sharing.

```powershell
# Review Windows reliability records (apply an incident-date filter).
Get-CimInstance Win32_ReliabilityRecords |
    Select-Object TimeGenerated, SourceName, ProductName, EventIdentifier

# Inspect registered applications (avoid Win32_Product enumeration).
$paths = @(
    'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
    'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
    'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
)
Get-ItemProperty -Path $paths -ErrorAction SilentlyContinue |
    Select-Object DisplayName, DisplayVersion, Publisher, InstallDate

# Inventory Windows services and DNS settings.
Get-CimInstance Win32_Service |
    Select-Object Name, DisplayName, State, StartMode
Get-DnsClientServerAddress |
    Select-Object InterfaceAlias, AddressFamily, ServerAddresses

# File metadata only; use an authorized literal path and do not execute it.
# Get-FileHash -LiteralPath $path -Algorithm SHA256
# Get-AuthenticodeSignature -LiteralPath $path

# Verify active endpoint antivirus protection.
Get-MpComputerStatus |
    Select-Object AMRunningMode, AntivirusEnabled,
      RealTimeProtectionEnabled, BehaviorMonitorEnabled,
      IoavProtectionEnabled, IsTamperProtected, AntivirusSignatureAge
```

The actual final audit applied narrowly scoped matching to services and registered applications, and tested whether the quarantined installer remained at its original location. No unreviewed inventory is included here.

## Post-remediation acceptance

| Check | Observed final result | Status |
|---|---|---|
| Defender running mode | Normal | PASS |
| Antivirus enabled | True | PASS |
| Real-time protection | True | PASS |
| Behavior monitoring | True | PASS |
| IOAV protection | True | PASS |
| Tamper protection | True | PASS |
| Signature age | 0 days | PASS |
| Targeted matching services | 0 | PASS |
| Targeted registered applications | 0 | PASS |
| Flagged installer at original location | False | PASS |

**Acceptance: 10/10 targeted audit checks passed.** The registered service/application checks are limited to the investigated components and their known matching criteria. File absence at the original path is consistent with the user-confirmed quarantine; it is not an all-files malware assessment. Browser functionality was verified by the owner and the removed entries were observed in screenshots before/after cleanup; the final PowerShell audit did not independently examine every browser configuration.

## Lessons learned / prevention

- A signed installer can still contain potentially unwanted offers.
- Antivirus scans, historical records and service inventory answer different questions. A clean scan alone does not establish absence of unwanted browser modifications.
- Protect an endpoint through a verified active antivirus; avoid redundant or expired products.
- Prefer trusted software sources and decline unsolicited bundled software. Keep the flagged installer quarantined and do not execute it again.
- Preserve private evidence and distinguish confirmed facts, hypotheses and unresolved attribution. Monitor recurrence; if symptoms return, reopen investigation and preserve new evidence before changes.
- For a work endpoint or suspected account compromise, follow organizational incident procedures and escalate rather than generalizing a personal-device cleanup into an enterprise response.

## Skills demonstrated

Windows troubleshooting, read-only PowerShell/CIM and Registry inventory, event analysis, service and DNS inspection, file hashing and code-signing verification, PUA quarantine, browser configuration recovery, controlled antivirus transition, evidence privacy and post-change validation.

**Interview talking point:** I investigated unexpected browser search redirection on my own Windows endpoint using read-only PowerShell and Windows Security. I removed identified unwanted software, quarantined a flagged installer, restored browser settings, and validated the resulting protection and targeted inventory. I distinguished the likely source from a proven root cause and kept private evidence out of the public portfolio.

## References

- [Microsoft Defender Antivirus status and modes](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-antivirus-windows)
- [Windows Security Protection History](https://support.microsoft.com/en-us/windows/security/windows-security/protection-history-in-the-windows-security-app)
- [Microsoft guidance on potentially unwanted applications](https://support.microsoft.com/en-us/windows/security/protect-your-pc-from-potentially-unwanted-applications)
- [Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/Microsoft.PowerShell.Utility/Get-FileHash)
- [Get-AuthenticodeSignature](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-authenticodesignature)

[Case study index](README.md) · [Portfolio home](../README.md)
