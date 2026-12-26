+++
date = '2025-10-01T20:16:51-06:00'
draft = false
title = "OPNsense Firewall"
slug = "opnsense_firewall"
+++

**Technologies:** Computer networking, Firewalls, Routing, DNS, Road warrior VPN \
**Project type:** Personal project \
**Duration:**  6 weeks \
**Status:** Complete, with ongoing updates

## Overview
This project was a prerequisite to [my self-hosted website project]({{< ref "fetznerdotme" >}}). Part of my security requirements for hosting the website on my personal network was that I segregate the server onto its own network. I needed a router and switch capable of VLAN tagging and firewalls rules for inter-VLAN routing.
The result: an isolated web server, segmented guest and work networks, and private remote access to my home PC.

## Key decisions
- **Dedicated firewall**: instead of a repurposed appliance; I needed multiple NICs with VLAN tagging
- **Integrated firewall, router, DNS, and DHCP**: a single device keeps configuration centralized
- **Make it my network's gateway**: A flat topology is easier, and it allows the road-warrior VPN access

## Technical details
The first iteration of this was an IPFire firewall running on a Raspberry Pi. The single NIC, lack of SSD storage, and lack of support for multiple VLANs on a single interface made this infeasible. 
I made a serious attempt at [porting the latest version of OpenWRT onto a Firebox T35]({{< ref "watchguard_openwrt" >}}), but lack of technical specifications of the proprietary board was a barrier, and using a router OS instead of a bone fide firewall was a compromise to begin with. 
I settled on getting a dedicated firewall appliance to run OPNsense firewall.

While I was hosting my own website on my home network, I was able to separate my server onto its own network, with the VLAN assigned by the router and switch. The firewall enforced that the only outbound connections to server could make were to the website's proxy, and a few services for updating the OS. That way, even a fully compromised server would have limited access to the rest of my network without also compromising the firewall. While I don't run the website from my home network anymore, I still use the same features to separate my guest and work computer's networks.

I have a handful of physical devices and virtual machines. Being able to address them by domain name instead of IP address is handy. OPNSense supports auto-DNS, so that DHCP clients get automatically registered in the DNS table. CNAME DNS records also allow creating DNS records for web-services running in containers, pointing to the proxy that handles its ingress.

Finally, since my firewall is also my public-facing router, I am able to use it as a persistent WireGuard VPN server. 
My phone and laptop have road warrior VPN clients so that they can connect to my home network and access my home PC's files, without directly exposing file-shares or other services to the public web. 

![A network topology diagram of the firewall and VLANs](/images/firewall_network.png?width=90%)

## Retrospective
I'm very satisfied with this project. My favorite part is the VPN from my phone to my home PC, which I hadn't realized was an option until I was further into it.
In my latest iteration of my home server, I'm actually aiming to move my server-specific rules onto a virtual router running on the server itself so that I can manage it with infrastructure-as-code tools, and minimize the impact of mistakes and misconfigurations on my home network. 
