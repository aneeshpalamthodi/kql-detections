# KQL detections

Detection and hunting queries for Microsoft Sentinel and Microsoft Defender, each mapped to MITRE ATT&CK.

| Query | What it catches | ATT&CK |
|---|---|---|
| [php2shell_correlation.kql](php2shell_correlation.kql) | Web server spawning a shell plus a new .php file in a web folder on the same host (PHP2Shell webshell drop) | T1190, T1505.003 |
| [privileged_vpn_login_new_ip.kql](privileged_vpn_login_new_ip.kql) | A privileged account on the VPN from an IP it has never used | T1078, T1133 |
| [outbound_volume_spike.kql](outbound_volume_spike.kql) | Internal hosts sending 10x their usual daily volume to the internet | T1041 |

Write-ups explaining each detection are on [aneeshsecurity.dev](https://aneeshsecurity.dev).

Field names may need adjusting for your log sources. Test in your own environment before turning any query into an analytics rule.
