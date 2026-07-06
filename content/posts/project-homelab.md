+++
authors = ["Samuel Rodrigues (dark_nuance)"]
title = "Portfolio Project: Laptop Homelab"
date = "2026-06-30"
description = "How I created a home server for free"
tags = [
    "sysadmin",
    "homelab",
    "docker",
    "debian",
	"self-host",
]
+++


### Part 1: Hardware & Setup
For my second project I'll showcase my homelab. It uses my old gaming laptop that was lying around, which prompted me to give it a new purpose.

It is a bit old by today's standards, but it still has some modest specs:
- CPU: Intel Core i5-10300H 4.5GHz
- RAM: 16Gb DDR4 2933MHz
- Disk 1: NVMe SSD 240Gb
- Disk 2: Mounted External 1Tb HDD
- Nvidia GTX 1650 Ti (although I'm not using it here)

...and is more than enough for running software like Jellyfin, Samba, and Minecraft.

![The laptop in question](/images/homelab/homelab_setup.jpg)
The laptop in question.

Now, the first thing was to choose an OS. For this project I originally pulled a lot of information from [Kalos's guide](https://chriskalos.notion.site/The-0-Home-Server-Written-Guide-5d5ff30f9bdd4dfbb9ce68f0d914f1f6#685e74e1db434bd9860278aec432fc34), and I had installed and setup everything on Ubuntu 24.04 LTS.

But for a private homelab, Debian kept calling my name. Their system is leaner, purely community made, and less opinionated. So I decided to wipe everything and install Debian 13 fresh now that I knew everything I wanted to run, and had enough setup experience with Ubuntu.

I also moved things that were previously running bare-metal, such as Jellyfin and Crafty (a management panel for Minecraft servers) to run in Docker instead, which let me keep the base system cleaner. I particularly liked that I could keep separate directories inside /home for each program, having docker-compose.yml inside with all the parameters I needed, allowing for easy updates and maintenance.

The Debian installation is different from Ubuntu, and you have to pay attention to two things:
- Leaving the root account password blank, which results in a sudo user being created automatically
- Unchecking any desktop environments so it runs headless (well, not actually since it's a laptop, but it can be configured to work with the lid closed)

After that I made sure the laptop's local IP was properly reserved in the router's DHCP, and that I could log in with OpenSSH installed.

The first thing I did was to mount my external 1Tb hard drive, which I was going to use for Jellyfin. Then, I updated the system's packages and got around to installing software.
I also set `HandleLidSwitch=ignore` inside `/etc/systemd/logind.conf` which again prevents laptop sleep when the lid is closed.


![Debian in all its glory](/images/homelab/deb_fastfetch.jpg)
Debian in all its glory.
### Part 2: Software & Configuration
Here is a basic list of the software I installed:
- Samba (for creating network volumes)
- Docker Engine (from their own repo)
- Tailscale (also from their repo)
- Cockpit (web admin dashboard)
- Uncomplicated Firewall (doesn't affect docker apps, but still a good practice)
- Fail2Ban (just something I always install for security)
- Btop (for quick analysis of processes)
- And just for fun, Fastfetch

I then enabled UFW with only the ports I needed open, such as 22 for SSH and 445 for Samba.
Cockpit also allows me to have a panel where I can easily manage updates, check storage and performance metrics, as well as system logs.

Let's quickly go over Samba: in the config file, I added the external drive from `/mnt` and configured the SMB share's name and path. Then, other devices in network can simply mount a network drive using the server's private IP and their file manager will show a new storage drive they can store files on. Very useful for example when I'm editing videos, and need to quickly show a pre-render to someone.
It also allows me to easily add media to Jellyfin since I've mounted the media storage within the SMB path!

### Part 3: Docker
Now, what about Jellyfin & Crafty? Instead of installing them bare-metal, I went with their official docker images.

Here's the basic workflow:
- New directory on /home -> create docker-compose.yml inside
- Import the vendor's recommended compose, modifying it to my needs (such as `/mnt` volumes, ports, etc)
- Enter `docker compose up -d` and the software is now running.
- For updating, I make sure the container is stopped with `docker compose down`, then `docker compose pull` and run it again.

Now all there was left to do was configure Jellyfin and Crafty to my liking. I created a user in Jellyfin, added libraries, and tested media.
For Minecraft though, there was still some configuration left to do.

I opened my router's dashboard again and forwarded the port 25565, so that people could connect to my server's public IP directly. Services like [PlayitGG](https://playit.gg/) existed which allowed for reverse proxying, but they added extra latency due to additional hops between the user and the host. There was also another problem: my server's public IP was dynamic, and would periodically change.

So here is the fix:
- I took another domain I had lying around on Hostinger
- Added a CNAME record pointing to a subdomain I created in DuckDNS
- Configured a simple cron job on my server that would update that subdomain with its public IP every 5 minutes

With this, all my friends have to do is type in `play.secretdomain.com` and they can connect to my world, because they are actually connecting to the DuckDNS subdomain which always keeps up with the laptop's current IP.

And for now that is about it. Obviously there were other quirks I've had to work around, such as the NVMe heating up and prompting warning logs, which I've resolved by installing a heatsink, etc.

I'll make sure to link new blog posts expanding on new projects that I implement with this homelab. So stay tuned!