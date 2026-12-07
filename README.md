# purple-team-recruitx
RecruitX web exploitation and detection
# RecruitX web application. penetration test and detection engineering

## Overview
I did a black box test on a web app called RecruitX. I found four different bugs and chained them together to get full access to the server. Finding bugs is only half the job. After I broke in, I put on my defender hat and wrote Splunk and Sigma rules to catch this exact attack in a real SOC.

The attack chain: IDOR, password reset hijack, malicious file upload, reverse shell.
The defense: web logs, firewall traffic, and SIEM rules.

## Repository structure
- `pentest_report.md` - The full technical report on how I broke in and how to fix it.
- `detections/splunk_detections.spl` - The Splunk queries I wrote to catch the attack.
- `detections/sigma_detections.yml` - The same rules but in Sigma format, so they work on any SIEM.

## Defensive engineering strategy
If I was defending this app, here is how I would spot my own attack:

1. Catching the upload (T1105): I would look at web logs for any POST requests to the admin upload page that end in `.phtml`.
2. Catching the shell (T1059): I would check firewall logs. If the web server suddenly makes an outbound connection to port 4444, that is a huge red flag.
3. Catching the IDOR (T1083): I would look for one IP address rapidly requesting user IDs in a row, like id=1, id=2, id=3.

## Key takeaways
- Chaining bugs is dangerous: None of the bugs were critical on their own. But together, they gave me full control of the server. This is how real hackers work.
- Client side filters do nothing: I bypassed the file upload filter in two seconds using Burp Suite.
- Detection matters: Even if an attacker uploads a shell, a good SIEM rule will catch the outbound connection and save the day.
