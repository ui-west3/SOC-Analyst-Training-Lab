# Splunk 00 — one HTTP login search

**Status:** repo only. No video.  
**Tool:** Splunk (SPL)  
**Pair:** [Hydra 00 ticket](../hydra-00-http-triage/artifacts/ticket.md)

A short study sheet for the search you will actually type on a SOC shift. The log is the same lab burst as the HTTP ticket, plus one lone typo so a threshold has something to ignore.

## 1) Scenario

Failed logins land in a SIEM. Decide which source is a burst, whether lockout fired, and whether any attempt succeeded.

## 2) Scope

- **In scope:** `artifacts/http-login.sample` in this folder. Lab addresses only.
- **Out of scope:** any index you do not own. Paste these searches only against this file or your own Splunk lab.

Upload the file in Splunk (Add Data → Upload) or drop it in the lab instance you already use for TryHackMe. Field names are `src_ip`, `user`, `result`, `detail`.

## 3) The six moves

| You want | SPL |
| --- | --- |
| Filter | `detail=bad_password` |
| Count | `stats count by src_ip, user` |
| Shape | `eval window_sec = last - first` |
| Keep the noisy row | `where fails > 5` |
| Show columns | `table src_ip, user, fails` |
| Check a control | `detail=lockout_triggered OR detail=blocked_lockout` |

Searches, in order, are in [commands.md](./commands.md).

## 4) What “done” looks like

- 14 failures from `127.0.0.1` in about 19 seconds, then lockout.
- 1 failure from `10.0.0.8` four minutes later. It does not cross `fails > 5`.
- 0 successes. Same verdict as the ticket: true positive, T1110, no password reset.

## 5) Takeaway

A single bad password is a person. Fourteen failures, one user, one address, then a lockout, is the search. The ticket already closed this case. This folder is only how that story looks in SPL.

| Tactic | Technique | Why | Detection | Mitigation |
| --- | --- | --- | --- | --- |
| Credential Access | T1110 | Repeated failed logins for one user | Fail count by `src_ip` + `user` over a short window | Lockout, which this log already shows |
