---
title: "OpenWrt Router Setup for Beginners: Internet, Wi-Fi & Backup"
date: 2026-12-05
slug: openwrt-router-setup-for-beginners-internet-wifi-backup
categories: ["OpenWrt", "Youtube Videos"]
youtube_id: HDkgHUCSz4U
description: "Set up an OpenWrt router for the first time in the LuCI web interface: factory reset without losing OpenWrt, get online with DHCP or PPPoE, fix the LAN IP conflict, set up 2.4 GHz and 5 GHz Wi-Fi, and download a backup."
---

You have a router running OpenWrt, and now you want it to do something useful. The stock firmware is gone, the web interface looks unfamiliar, and the first question is where to start. The good news is that OpenWrt already works out of the box. After a factory reset it hands out IP addresses on the LAN, asks the upstream router for internet on the WAN, and puts NAT in the middle. This guide is about claiming that working router and shaping it.

In this guide I set up an ASUS router running OpenWrt 25.12, all in the LuCI web interface, no terminal. The steps: factory reset, confirm the router already has internet, set a root password, fix the LAN IP conflict, get online with DHCP or PPPoE, set the DHCP pool and client DNS, turn on 2.4 GHz and 5 GHz Wi-Fi, then check the firewall, set the time, and download a backup.

## Your Values

Every value below is an example. Replace it with your own.

- Router: ASUS RT-AX53U, OpenWrt 25.12.
- Upstream router: the main home router, already online, handing out addresses by DHCP.
- OpenWrt LAN address: 192.168.1.1 by default. If the upstream router uses the same address, change it, for example to 192.168.2.1.
- Wi-Fi names: one per band, for example Home-5G and Home-2G, with one shared password of your own.
- DNS for clients: Cloudflare at 1.1.1.1 and Google at 8.8.8.8, as an example.
- Login: user root, no password before you set one.

## Before You Start

You need a router that already runs OpenWrt. This guide does not cover flashing the firmware. If your router has settings or packages you want to keep, download a backup first, before you reset anything. The backup file itself can contain Wi-Fi passwords and other credentials, so keep it private.

You also need a computer with an Ethernet cable. Wi-Fi is off by default on a fresh OpenWrt router, so the first setup happens over a cable. The phone comes later, after Wi-Fi is up. And after every change in LuCI, press Save and Apply. Save alone is not enough, and this is where beginners get stuck.

One more fact before you start: a factory reset does not remove OpenWrt. The firmware lives in a read-only partition. A reset wipes settings and installed packages only, and restores the first-boot defaults.

## Start from a Factory Reset

**Step 1: Reset to a clean state.** Hold the reset button for a few seconds. The router reboots and comes back with no password, no settings, and OpenWrt still installed. The default address is 192.168.1.1 again. This is the shared starting point for the whole guide, and it is also the fix when you inherit a router with an unknown configuration or a forgotten password.

## Watch It Work with Zero Configuration

**Step 2: Plug it in and check.** Connect the WAN port of the OpenWrt router to a LAN port of the main router, and connect the computer to a LAN port of the OpenWrt router. The laptop is set to get an address automatically, and the OpenWrt router hands it one straight away. On the laptop, the default gateway is 192.168.1.1, which is the OpenWrt router, and the DNS server is the router too.

This is the moment the video is built around. With zero configuration, the router already works: the LAN side has a DHCP server, the WAN side is a DHCP client, and NAT sits in the middle. The rest of this guide is shaping a router that already gives internet, not building one from nothing. That only holds while the upstream router gives internet by DHCP and its address sits outside the 192.168.1.0/24 subnet. If step 2 gives you no internet, the LAN IP conflict below is suspect number one.

## Set the Root Password

**Step 3: Log in to LuCI.** Open 192.168.1.1 in a browser. The web interface is called LuCI. The default username is root, with no password. Click Login and you land on the status page.

**Step 4: Set a strong root password.** Open System, then Administration. Enter a complex password, confirm it, and click Save. Then log out and log back in with the new password, to prove it works. Do this before anything else. Until the password is set, anyone on the LAN can open LuCI with no credentials at all. On OpenWrt 25.12, LuCI also asks whether to check automatically for online firmware upgrades. I turn that check off here.

**Step 5: Take a tour of the status page.** The status page shows the hostname, the router model, the CPU architecture, the OpenWrt version and kernel version, local time and date, uptime, load average, memory, and disk use. Port status shows which LAN ports are plugged in. The DHCP leases table shows the laptop, its address, its MAC address, and the remaining lease time. From the same table, the Reserve IP button pins that address to the laptop's MAC address, so it always gets the same IP. The IPv6 table is empty, and nothing shows under wireless yet, because the Wi-Fi interfaces are disabled.

## Fix the LAN IP Conflict

**Step 6: Check the upstream router first.** Open Network, then Interfaces. The LAN interface shows the default address 192.168.1.1. That address is also the default on most home routers. If the upstream router uses it too, two routers claim the same address, and the setup breaks in confusing ways.

**Step 7: Change the LAN address when it clashes.** Edit the LAN bridge and set a new address outside the upstream subnet, for example 192.168.2.1, then remove the old address. Click Save and Apply. OpenWrt rearranges the DHCP server automatically. After a few seconds the router answers at the new address, so open it in the browser and log back in. If the upstream router has a different address, or OpenWrt fully replaces the home router, keep 192.168.1.1. This is a check, not a blind change.

## Get Online

**Step 8: Connect the WAN cable.** One side goes to a LAN port of the upstream router, the other to the WAN port of the OpenWrt router. After a few seconds the TX and RX counters move, and the WAN interface shows the address the upstream DHCP server gave it, with subnet mask, gateway, and DNS. From here the OpenWrt router has internet access.

**Step 9: Test it.** Open Network, then Diagnostics, and ping openwrt.org. The router answers. Then, on the laptop, ping a public site. It works too. OpenWrt already has the NAT rules and firewall configuration needed to give internet to the clients. The WAN interface is a DHCP client by default, which is why this just works.

**Step 10: Use PPPoE when the ISP requires it.** Some ISPs do not hand out internet by DHCP. They expect a PPPoE login. In that case, open Network, then Interfaces, and add a new interface. Set the protocol to PPPoE, give it a name, and set the device to the WAN interface. Enter the username and password the ISP gave you. Get the credentials from the ISP before you start. ISP VLAN tagging on the WAN and PPPoE troubleshooting are outside this guide.

## DHCP and DNS for Your Clients

**Step 11: Set the DHCP pool.** Edit the LAN interface and open the DHCP Server tab. Under General Setup you set the lease time. Under IPv4 Settings you set the pool: the start address, for example 100, and the limit, for example 150 addresses. That is the range the router hands out to clients.

**Step 12: Choose the DNS your clients receive.** By default the router gives its own address as the DNS server to the clients. To hand out public DNS instead, use the DHCP Options field with option 6, the DNS server option: the option number, a comma, then the addresses, for example 1.1.1.1 and 8.8.8.8. Click Save, then Save and Apply. The change applies at the next lease renewal. To see it right away, turn the client interface off and back on. Any DHCP option can go in this field, not just DNS.

**Step 13: Set the DNS the router itself uses.** The router got its own DNS from the upstream DHCP server. To change that, edit the WAN interface, open Advanced Settings, uncheck "Use DNS servers advertised by peer", and enter your own DNS servers. This matters when the router itself needs to resolve names, for example when it downloads a package. Note the difference: step 12 sets the DNS the clients get, this step sets the DNS the router uses.

## Turn On Wi-Fi

**Step 14: Configure both bands before enabling.** Open Network, then Wireless. This router has two radios, one for 2.4 GHz and one for 5 GHz, and both are disabled by default. Set the name and the password before you enable either one. The moment Wi-Fi is enabled it broadcasts, and if no password is set yet, it broadcasts open as "OpenWrt".

Start with the 5 GHz radio. Click Edit. The mode is Access Point, which is correct: this radio serves clients. Set the SSID, for example Home-5G, and keep the network on LAN. Under Wireless Security, pick an encryption method. The video uses WPA2-PSK with WPA3 mixed mode, so older devices can still connect. Enter the Wi-Fi password and click Save. Then do the same for the 2.4 GHz radio, for example Home-2G with the same password. Channel and channel width can stay on their defaults. Click Save and Apply. Both interfaces are configured now, but neither is enabled yet.

**Step 15: Enable and test.** Click Enable on both interfaces. Then turn on Wi-Fi on the laptop, find the two networks, enter the password, and join. Back in LuCI, the wireless page shows the associated stations: the laptop, its MAC address, and the traffic on each radio. Now unplug the Ethernet cable. The laptop stays online over Wi-Fi.

## Firewall, Time, and Backup

**Step 16: Leave the firewall defaults alone.** Open Network, then Firewall. The default zones are LAN and WAN. Devices on the LAN can reach the internet, and new connections coming in from the WAN are restricted. That is also why this router is managed from a LAN port, not from the WAN interface. For this setup, keep the defaults.

**Step 17: Set the time and timezone.** Open System, then General Settings. Check the local time and date, and sync with the browser or an NTP server when it is wrong. Set the timezone. Accurate time matters because the logs are what you read when something goes wrong later.

**Step 18: Download a backup.** Open System, then Backup / Flash Firmware. Click Generate archive, and a file downloads to the computer. That file holds the whole configuration you just built. To restore it, upload the archive on the same page. The same page also handles firmware upgrades: upload the sysupgrade image for this exact router model. And the red Perform reset button is the same factory reset from step 1. Keep the backup private. It can contain Wi-Fi passwords and other credentials.

## Honest Limits

This guide covers the first setup only, and three things are deliberately left out. Package updates with the APK package manager are not covered here, even though OpenWrt 25.12 uses APK. Firmware upgrades are mentioned but not performed: the sysupgrade image has to match the exact router model, and that is a separate video. And there is no troubleshooting section: the 30-second LuCI auto-rollback and failsafe mode are not demonstrated on camera, so if a change locks you out, read the OpenWrt failsafe documentation before you touch anything.

One more scope note. The Wi-Fi here uses WPA2-PSK with WPA3 mixed mode, not WPA3 only, because older devices need the fallback. And the backup belongs to this router model. It does not restore cleanly onto a different model.

## Final Thoughts

The surprise of this video is how little there is to do. A factory reset does not remove OpenWrt, and a fresh router already gives internet with zero configuration. The real work is claiming it: a root password, a LAN address that does not clash, Wi-Fi that starts protected instead of open, and a backup taken while everything still works. From here the next videos start: installing on a router, the security basics, AdGuard Home, and a WireGuard server.

## Links

[OpenWrt LuCI project](https://github.com/openwrt/luci)

[OpenWrt network configuration](https://openwrt.org/docs/guide-user/network/network_configuration)

[What is OpenWrt? The Powerful Open-Source OS for Your Router](https://ramtin.zone/posts/what-is-openwrt-the-power-of-open-source-in-your-router/)

[Watch the video: OpenWrt Router Setup for Beginners: Internet, Wi-Fi & Backup](https://www.youtube.com/watch?v=HDkgHUCSz4U)
