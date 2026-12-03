# Windows Endpoint Incident Investigation

**Academic case study · Incident response · Elastic Security · DFIR-IRIS**

I investigated a suspected phishing incident involving a Windows endpoint. By correlating endpoint alerts and reconstructing the sequence of events, I found evidence of unauthorized remote access, persistence, and changes to security controls. I also investigated a possible data exfiltration alert and documented what the available evidence could establish.

## Investigation workflow

1. **Reviewed the suspected phishing email.** I examined the `.eml` file and assessed whether it could be linked to the endpoint activity.
2. **Correlated alerts in Elastic Security.** I compared timestamps and endpoint activity to connect process execution, account changes, and security configuration changes.
3. **Documented the case in DFIR-IRIS.** I recorded the affected asset, indicators, relevant events, evidence, and conclusions.
4. **Proposed response actions.** I used the findings to recommend containment and recovery measures.

## Key events

| Stage | What I observed | Why it mattered |
| --- | --- | --- |
| Execution | An executable disguised as a PDF ran on the Windows endpoint. | It gave me a starting point for investigating the subsequent activity. |
| Remote access | Process and network activity were consistent with an unauthorized remote session. | The evidence supported the conclusion that the endpoint had been compromised. |
| Account changes | A new local account was created and added to the Administrators group. | The account gained administrative privileges on the host. |
| Persistence and defense changes | Registry changes indicated persistence, and the Windows Firewall was disabled. | The changes indicated an attempt to maintain access and weakened a host security control. |
| Possible data transfer | Elastic flagged an outbound transfer of approximately 16 GB. | The alert warranted investigation, but the available evidence did not establish that data had been exfiltrated. |

## Findings and limitations

- **Endpoint compromise:** The combined evidence supported unauthorized remote access and follow-on activity on the Windows host.
- **Initial access:** Phishing was the leading hypothesis. I could not verify which email, if any, directly triggered execution.
- **Possible exfiltration:** The transfer occurred after the compromise, but I could not link the destination to attacker-controlled infrastructure or confirm what data had been transferred.

## Supporting evidence

The screenshots below come from a simulated incident investigated as part of an academic project.

### 1. Suspected phishing email

![Simulated phishing email threatening account deletion within 24 hours](./suspected-phishing-email.webp)

*The email impersonates Outlook support and threatens account deletion within 24 hours to pressure the recipient into clicking a download link. I examined it as a possible entry point. Its connection to the endpoint activity remained unverified.*

### 2. Endpoint process tree

![Windows process tree showing an executable disguised as a PDF launching cmd.exe](./process-tree.webp)

*The process tree shows an executable disguised as a PDF launching `cmd.exe`. I used this evidence to trace what happened on the endpoint after the file ran.*

### 3. Elastic Security alert timeline

![Elastic Security alerts listed by timestamp](./elastic-alerts.webp)

*I correlated alerts for malware activity, local account creation, privilege changes, and firewall disablement to reconstruct the sequence of events. A separate alert flagged possible data exfiltration. The available evidence was insufficient to confirm it.*

## Recommended response

Isolate the affected endpoint, preserve relevant host and network evidence, investigate the newly created administrator account, and review outbound traffic to determine the scope and nature of the transfer.
