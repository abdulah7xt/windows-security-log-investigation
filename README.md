# Windows Security Log Investigation

A beginner log analysis project investigating repeated failed logons (Event ID 4625) on my own Windows computer.

**Result:** The cause of the failures is **undetermined**. The evidence collected neither establishes malicious activity nor rules it out.

📄 [Read the investigation report](investigation-report.md)

## Objectives

- Review failed and successful logon events in the Windows Security log
- Compare event fields to look for relationships
- Check the process named in the failed events
- Report what the evidence does and does not show

## Tools and data sources

| Item | Use |
|---|---|
| Windows Event Viewer (Security log) | Event IDs 4625 and 4624; search for 4688 |
| File Properties, Digital Signatures tab | Verify the signer of `chrome.exe` |

## Methodology

1. Reviewed Event ID `4625` (failed logon) entries and examined two samples in detail.
2. Compared their logon type, caller process, process ID, logon ID and status codes.
3. Compared them with a sample Event ID `4624` (successful logon).
4. Checked the install path and digital signature of the caller process.
5. Searched for related process creation (`4688`) and successful interactive logon events.

## Key findings

- More than 10 failed logon events were observed.
- Both samples showed Logon Type `2`, caller process `chrome.exe` and status/substatus `0xC000006E`.
- The sampled `4624` event was a service logon by `SYSTEM` and did not match the failures.
- `chrome.exe` was in its expected folder with a valid Google LLC signature.
- No matching successful interactive logon or relevant `4688` event was identified.

## Limitations

- Only two failed events and one successful event are documented in detail.
- No malware scan or remediation was performed.
- The cause was not reproduced or tested.

## Skills demonstrated

- Windows logon event analysis
- Comparing and correlating event fields
- Separating observations from hypotheses
- Sanitizing evidence for publication
- Reporting uncertainty honestly

## Privacy

Raw event exports are not included. Screenshots are cropped to remove identifying details. Account names and identifiers are redacted.
