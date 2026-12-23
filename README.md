# 🏠 Homelab notes

Problems I've worked through on my home network, and what I learned from them.

My setup is mostly TP-Link Omada networking, Synology NAS, Home Assistant, and a Prometheus and Grafana monitoring stack running in Docker.

## 📚 Lessons learned

| Date | Write-up | In one line |
|---|---|---|
| 2026-12-23 | [Automating Z-Wave controller backups without relying on the internal scheduler](lessons-learned/zwave-js-ui-automated-nvm-backup.md) | A missing scheduled NVM backup led to a centrally managed and independently verified backup process |
| 2026-12-22 | [The hourly CPU bursts on my Omada switches weren't hourly](lessons-learned/omada-snmp-cpu-spikes.md) | SNMP polling spiked the CPU every minute, and the graph made it look like once an hour |

## ⚠️ Please note

- These notes describe what worked on my equipment and firmware. Test before copying anything.
- Passwords, tokens and network addresses have been removed or changed.
