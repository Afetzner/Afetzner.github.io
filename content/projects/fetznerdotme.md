+++
date = '2026-01-01T00:00:00-00:00'
draft = false
title = 'This Website!'
slug = "fetznerdotme"
+++

### You're looking at it, right now. Innit neat?


## Overview
I built this site to have a portfolio, learn to host a website, and fill a gap in my web development skills, since in college I mostly left the front end to teammates.

**Technologies:** Podman, Fedora Server, cloudflared reverse-Proxy, DNS, Caddy \
**Project type:** Personal project \
**Duration:** 4 weeks \
**Status:** Completed, with occasional updates


## Key decisions
- **Static site:** No server-side computing to run or secure. Caddy just serves files.
- **Isolation:** Caddy ran in a rootless Podman container under a limited service account, with SELinux enforcing access controls.
- **Cloudflare Tunnel:** It got me past my ISP's CGNAT without a static IP, and hid my home IP.
- **Network segmentation:** The server sat on its own VLAN, with outbound traffic allowed only to Cloudflare and OS updates.
- **Move to GitHub Pages:** I gave up self-hosting so that moves and outages wouldn't take the site down.


## Technical details
The first iteration I hosted myself. My goal was to go from zero to publicly visible webpage completely on its own server, while maintaining security. 
I had a Dell tower server running Fedora server.
The server ran a Podman rootless container, running as a service account with limited permissions, and Fedora comes with Security Enhanced Linux (SELinux) that enforces OS-level mandatory access controls. Further, the website is static, so a Caddy server serving static HTML/CSS/JavaScript was all I needed, without any server-side computing. 

I was hosting the server from my personal residence, where I would not be able to get static IP address from my internet service provider. Instead, I used cloudflared (cloudflare Daemon,) which is a reverse proxy that can connect through my ISP's CGNAT that would have blocked me otherwise. It also had the added benefit of hiding my personal IP address. 

Finally, I segregated the server onto it's own VLAN with a firewall disallowing outbound connections except to the Cloudflare servers proxying the website, so should the server be compromised, it would have limited access to the rest of my network.

Eventually, I moved the website onto a Github pages website. This was primarily so that I didn't have to worry about website downtime when I was moving, had a power/service outage, etc, but it certainly simplified hosting it too. It also made it easier to trigger deployment to the website with pushes to the git repo that hold's the website, simplifying CI/CD.

Still, I am a systems engineer, not a web developer, so I wanted to minimize the effort and friction to creating new pages. I use a static site generator Hugo that lets me write in markdown, and have it automatically converted into HTML/CSS. It also lets me choose from a slew of themes and visual templates; that way I can spend minimal time trying to make the webite look nice.

## Retrospective
I learned several ways to containerize and isolate public web services. Publishing is now easy enough that the hardest part is writing. 

