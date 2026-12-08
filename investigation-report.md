# Investigation Report: Repeated Windows Logon Failures

## 1. Summary

More than 10 failed logon events (Event ID `4625`) were observed on a personal Windows computer. Two samples from December 7, 2026 named Google Chrome as the caller process. **The cause remains undetermined.**

## 2. Background

Event ID `4625` records a failed logon attempt. On its own, it does not establish malicious intent.

## 3. Observations

### 3.1 Failed logon samples (4625)

Times are as recorded during the investigation (local time).

| Field | Sample A | Sample B |
|---|---|---|
| Date | December 7, 2026 | December 7, 2026 |
| Time | 6:30:26 PM | 9:42:26 PM |
| Logon Type | `2` (interactive) | `2` (interactive) |
| Target account | `<LOCAL_USER>` | `<LOCAL_USER>` |
| Caller process | `chrome.exe` | `chrome.exe` |
| Caller PID | `0x2a10` (10768) | `0x2a10` (10768) |
| Subject logon ID | `<REDACTED_ID>` | `<REDACTED_ID>` (same as A) |
| Status | `0xC000006E` | `0xC000006E` |
| SubStatus | `0xC000006E` | `0xC000006E` |
| Source IP | Not recorded | Not recorded |

Caller process path: `C:\Program Files\Google\Chrome\Application\chrome.exe`

The samples were about 3 hours 12 minutes apart.

#### Failed logon timeline

Event Viewer was filtered to Event ID `4625` from December 7, 2026. These entries were visible in the captured view, which may not be the complete list. Only the 6:30:26 PM and 9:42:26 PM events were examined in detail.

| Date (2026) | Time |
|---|---|
| December 7 | 6:30:26 PM |
| December 7 | 6:32:37 PM |
| December 7 | 9:39:20 PM |
| December 7 | 9:42:26 PM |
| December 7 | 9:43:23 PM |
| December 7 | 9:45:41 PM |
| December 7 | 10:22:24 PM |
| December 8 | 12:34:24 AM |

Four of these fall within about six and a half minutes (9:39 to 9:45 PM). Timing alone does not show why they occurred.

![Filtered Event Viewer list of 4625 events](images/4625-event-list.png)

### 3.2 Successful logon sample (4624)

| Field | Value |
|---|---|
| Logon Type | `5` (service) |
| Account | `NT AUTHORITY\SYSTEM` |
| Process | `C:\Windows\System32\services.exe` |

### 3.3 Other checks

- **Executable:** Windows reported a valid digital signature for `chrome.exe`, signer Google LLC.

![Google LLC embedded signature on chrome.exe](images/chrome-signature.png)

- **Process creation:** No relevant `4688` event from December 7 was found.
- **Successful logon:** No matching successful interactive logon was identified.
- **User context:** I saw no Windows password prompt during normal Chrome use. I regularly sign in to websites and sometimes forget passwords, but no link between that and these events has been established.

## 4. Comparison

| Attribute | 4625 samples | 4624 sample | Match? |
|---|---|---|---|
| Account | Local user | `SYSTEM` | No |
| Logon Type | `2` | `5` | No |
| Process | `chrome.exe` | `services.exe` | No |

## 5. Analysis

**Shared fields.** The two failures share a caller process, PID, subject logon ID and status. This suggests they may be related, for example coming from the same running process and logon session. It does not prove a common root cause.

**Status code.** `0xC000006E` is `STATUS_ACCOUNT_RESTRICTION`, which indicates that an account restriction blocked the logon. It is not treated here as proof that a wrong password was entered. The specific restriction was not determined.

**Chrome checks.** The expected path and valid signature are useful checks of the file. They do not prove that all activity by the running process was benign.

**Missing 4688.** Not finding an event does not show that nothing happened. Process creation auditing may not have been enabled; I did not confirm the setting.

## 6. Hypothesis (not tested)

Public bug reports describe Chrome on Windows attempting a logon with an empty password to check whether the account password is blank, which can create a `4625` event with Logon Type `2` ([example report](https://github.com/vercel-labs/agent-browser/issues/2232)).

This could be relevant, but it is unconfirmed here. The reports reviewed mostly involve newly created browser profiles and several show substatus `0xC000006A`, while these samples show `0xC000006E`.

## 7. Final assessment

| Question | Answer |
|---|---|
| Did failed logons occur? | Yes |
| Which process was named in the samples? | `chrome.exe` |
| Was malicious activity established? | No |
| Was benign activity established? | No |
| Root cause | **Undetermined** |

## 8. Recommended next steps (not yet performed)

- Review the remaining `4625` events to see whether they share the same fields.
- Check whether process creation auditing is enabled.
- Note Chrome activity at the time of any new failure and try to reproduce it.
- Check the account's password and sign-in restriction settings.
- Run a malware scan with an up-to-date security tool.
