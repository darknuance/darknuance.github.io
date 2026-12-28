+++
authors = ["Samuel Rodrigues"]
title = "GitHub Pages Website"
date = "2026-06-27"
description = "How I created this website"
tags = [
    "linux",
    "ci-cd",
    "github-pages",
    "cloudflare",
    "hugo",
]
+++

The first project to be featured in this site is well... the site itself.
I had originally set out to configure a webpage from scratch in order to learn more about linux production workflows.
This is a hands-on project to force me to get stuck and troubleshoot things.
Here are some of the problems I encountered and how I solved them:

# Where to host the website
I have another project in which I repurpose my old gaming laptop into a homelab, but that's not what's being used here.
I knew that for a public facing website, I wanted something isolated and more reliable than a home device (which depends on my electricity and internet connection uptime), so I decided to go with a cloud VPS.

At first I had decided to go with Hetzner due to their price-to-performance, but setting up an account was a nightmare, and their system simply did not want to work in verifying my identity. I briefly settled on DigitalOcean, where I learned to configure a Linux host and secure it for the public facing web. Nowadays, I use GitHub Pages with Actions, so that any changes to my website can be pushed and built automatically thanks to the magic of CI/CD.

# Adding Cloudflare DNS
Once the server was stable and secured, I added my domain samuelrodrigues.com to my cloudflare account in order to setup DNS records.
Cloudflare was the obvious choice here because their free tier is remarkably generous.
I created the A records pointing my domain to GitHub, as well as TXT and CNAME records, but since Pages handles HTTPS, I set the records to DNS only.

# Creating the site content
So then my basic infrastructure was up and running, secured, and properly configured. I already had a vibe-coded HTML page as a placeholder, but I knew I had to do better.
My goal was to avoid spending time learning web stack dev, since that's not within my scope. At the same time, I wanted something efficient and secure; so I went with [Hugo](https://gohugo.io/).

Hugo is amazing for making a website: you download it, create a directory, initialize a repo, then add a theme. From there, all you have to do is edit it with your own content. This also allowed me to understand more about Git and how to maintain a repository, crucial for my website.