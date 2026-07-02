Intrusion Detection System (IDS) and Intrusion Prevention System (IPS)

What is an IDS?

An Intrusion Detection System (IDS) monitors network traffic for suspicious activities and security threats. It detects attacks and generates alerts but does not block malicious traffic automatically.

How IDS Works

1. Captures network packets.
2. Compares traffic against known attack signatures or detects unusual behavior.
3. Generates alerts when suspicious activity is identified.
4. Sends logs to security administrators for investigation.

Advantages

- Detects attacks
- Provides detailed logs
- Helps incident response

Limitations

- Cannot stop attacks automatically
- May produce false positives

---

What is an IPS?

An Intrusion Prevention System (IPS) actively monitors network traffic and automatically blocks malicious activities before they reach the target system.

How IPS Works

1. Monitors network traffic in real time.
2. Detects malicious patterns using signatures or anomaly detection.
3. Blocks or drops malicious packets.
4. Logs the incident and alerts administrators.

Advantages

- Prevents attacks automatically
- Stops malware and exploits
- Reduces security risks

Limitations

- Incorrect rules may block legitimate traffic.
- Requires regular updates.


Common Detection Methods

Signature-Based Detection

Matches network traffic against known attack signatures.

Example:
Detecting a known SQL Injection payload.



Anomaly-Based Detection

Identifies behavior that differs from normal network activity.

Example:
A sudden increase in network traffic that may indicate a DDoS attack.



## Conclusion

IDS and IPS complement firewalls by identifying and responding to security threats. While an IDS focuses on monitoring and alerting, an IPS provides active protection by blocking malicious traffic before it reaches the target system.
