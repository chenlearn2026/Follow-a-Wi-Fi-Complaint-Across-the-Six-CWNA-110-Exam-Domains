# Follow-a-Wi-Fi-Complaint-Across-the-Six-CWNA-110-Exam-Domains
A campus team has one afternoon to investigate a wireless complaint. Staff can join the network, yet calls break up between two meeting rooms. Someone suggests buying a larger access point. A more productive first move is to define what must work, identify where the client was standing and agree on a test that would show improvement. That sequence draws together the six domains of the Certified Wireless Network Administrator exam.

Use CertQueen [CWNA-110 exam questions](https://www.certqueen.com/CWNA-110.html) alongside a notebook of observations. For each scenario, write a prediction that an administrator could test. “The user needs better Wi-Fi” is difficult to evaluate. “The call fails only while crossing this doorway, with this client, during the busy hour” gives the next investigator a place to start.

## Format and study priorities

CWNA-110 is an English-language remote-proctored exam with 60 questions in 90 minutes. Both single-choice and multiple-answer decisions matter. The standard passing threshold is 70%, with an 80% threshold for instructors. When reviewing a scenario, identify the quantity being measured, the observation point and the requirement before selecting a tool or configuration change. CWNP lists a fee of USD 274.99 and a three-year credential validity period. The exam has no mandatory prerequisite. Basic networking and TCP/IP knowledge, CNAE-equivalent knowledge and at least a year of WLAN experience are recommended.

| Domain | Weight | Study task |
|---|---:|---|
| RF technologies | 15% | Calculate SNR and EIRP with the correct units. |
| Regulations and standards | 20% | Relate a channel plan to client capabilities and local rules. |
| Protocols and devices | 20% | Trace discovery, association and access to the medium. |
| Architecture and design | 15% | Verify power, forwarding and supporting services. |
| Network security | 10% | Connect the choice of authentication to the access requirement. |
| RF validation and remediation | 20% | Reproduce an application failure and document the retest. |

## Work the doorway case from the client outward

Start with the person making the call. Determine whether the device stayed connected, whether the problem occurred in both directions and whether the same call worked while stationary on either side. Record client model, location and time. If the stationary case fails too, the investigation should expand beyond roaming. If only one handset reproduces the problem, include a comparable device before proposing a site-wide change.

Next, compare the access point’s observations with the client’s. A strong downlink says little about an uplink struggling to reach its receiver. Inspect signal and noise together. A received signal of −65 dBm with a noise floor of −92 dBm gives 27 dB of separation. If the noise rises while signal remains steady, that margin shrinks. Compare the reading with actual call behavior before declaring any one number sufficient.

## Check configuration assumptions against the deployment

Read the cell layout alongside the channel plan. Identify where two cells overlap, which channels they use and what clients can actually support. Note the configured country and available spectrum. If a new access point recently replaced an older unit, check negotiated PoE and enabled radios as well as antenna orientation. A like-for-like mounting position does not prove that the new radiation pattern serves the same doorway.

Look at the authentication path separately. An association response, an enterprise authentication result and an address lease establish different facts. Place them on a timeline so a delay in one service does not become a reason to change every radio. Ask the identity or network-services team for the relevant interval rather than a whole day of unrelated logs.

## Choose evidence that can change the decision

A packet capture can show retries and management exchanges for frames the receiver decodes. Spectrum observations can reveal channel energy that does not yield readable frames. Timed application measurements show whether a user-facing requirement was achieved. Choose the instrument that can resolve the specific uncertainty in your timeline. Record its channel, position and clock so another person can align the evidence.

## Finish with a reproducible acceptance record

Repeat the same call, route and load after the approved change. Check a neighboring room that previously passed. In your final note, distinguish the observed improvement from anything still untested. This is also a useful way to review missed exam items: name the evidence that supported your choice, the assumption that proved wrong and the measurement that would have settled it. Those habits are directly relevant to the administrator who must sign off a working WLAN and explain its behavior to colleagues.
