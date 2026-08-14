+++
title = "Projects"
slug = "projects"
+++

I focus on projects that solve real world problems or deepen my knowledge of Linux, infrastructure, and development workflow. Each project includes source links and a detailed technical write-up:

1. Linux Website Infrastructure ([blog post]({{< relref "posts/project-web-infrastructure.md" >}}))

	Self-hosted static website deployed on Ubuntu, to gain hands-on experience with linux system administration and production infrastructure.
	- Built with Hugo (no Github Pages or Netflify)
	- Reverse proxied with Nginx
	- Cloudflare DNS + TLS
	- Production monitoring (planned)
	- Automated backups (planned)

	Links:
	- [backend config](https://github.com/darknuance/sam-portfolio-config)
	- [hugo files](https://github.com/darknuance/sam-portfolio-production)

2. Homelab Setup ([blog post]({{< relref "posts/project-homelab.md" >}}))

	Server for home use built with Debian and a repurposed laptop, to gain hands-on experience with useful self-hosted apps.
	- Docker apps with compose configs
	- DuckDNS for Minecraft hosting
	- Samba for network shared storage
	- Cockpit for web dashboard admin
	- Tailscale for secure access from outside the LAN

	Links:
	- [docker compose files](https://github.com/darknuance/sam-homeserver-compose)

3. Game made from scratch using Raylib and C

	- *planned*