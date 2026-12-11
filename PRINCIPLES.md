# Principles

These are design goals. The last column says how far each one has been shown.

| Principle | Meaning | Shown so far |
| --- | --- | --- |
| **A separate decision** | The system that proposes an action does not decide whether it is allowed. | The decision ran in a trusted application in emulated TrustZone, apart from the requesting client. |
| **Veto before effect** | A denied or malformed request must not cause the effect. No answer is not permission. | Four vetoed requests produced no effect marker. The marker is written by client software, not a physical output. |
| **No bypass** | The requester cannot rewrite the rules or reach the output another way. | Not shown. The client still controls the marker, and resistance to a privileged attacker is untested. |
| **Evidence that can be checked** | A reviewer can trace each request to its decision and effect. | The captured ledger and markers pass an offline check. The ledger is not proven tamper-proof. |

## How claims are made here

- Each result states what was tested and what was not.
- A result from emulation is not presented as a hardware result.
- AEM is meant to work alongside functional safety systems, not replace them.

AEM is not presented as patent pending. This page does not describe the legal status of any past filing.
