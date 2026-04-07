---
### Fail2ban Web Control
  - View the global status of Fail2ban
  - See active jails and their details
  - Ban/unban IP addresses
  - The solution is available as a Docker container or can be installed from GitHub.
  - **Container image:** https://hub.docker.com/r/oweitman/fail2bancontrol
  - **Repository:** https://github.com/oweitman/fail2bancontrol 

---
### Fail2ban UI
  - Central dashboard for maintaining multiple Fail2ban instances (local and remote)
  - Active jails, banned IPs overview, manual ban/unban, jail/filter management (create / edit / delete)
  - Filter testing and hot-debugging features through the webUI on selected servers
  - Integrated alert-providers such as email / webhook / Elasticsearch to parse and forward alerts
  - **Repository:** https://github.com/swissmakers/fail2ban-ui  
  - **Container image:** https://hub.docker.com/r/swissmakers/fail2ban-ui  
  - **Docs:** [Installation](https://github.com/swissmakers/fail2ban-ui/blob/main/docs/installation.md) · [Configuration](https://github.com/swissmakers/fail2ban-ui/blob/main/docs/configuration.md) · [Troubleshooting](https://github.com/swissmakers/fail2ban-ui/blob/main/docs/troubleshooting.md)
