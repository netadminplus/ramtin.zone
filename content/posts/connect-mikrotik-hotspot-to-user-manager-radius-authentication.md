---
title: "Connect MikroTik Hotspot to User Manager | RADIUS Authentication (RouterOS 7)"
date: 2026-12-02
slug: connect-mikrotik-hotspot-to-user-manager-radius-authentication
categories: ["MikroTik", "Youtube Videos"]
youtube_id: 8xmPnSbWtxk
description: "Move your MikroTik Hotspot from local users to User Manager, the built-in RADIUS server for RouterOS: install the package, point the Hotspot at RADIUS, build a 24-hour guest plan with a 100 GB and 8 Mbps limit, and test it from a phone."
---

Local Hotspot users work fine until your guest Wi-Fi grows past one router. A hotel, a cafe, or a school needs more: different plans for different guests, a time limit that actually expires, a data limit that actually stops, and one place to see who is online. Local users on the router give you none of that. User Manager does. It is the RADIUS server built into RouterOS, and it turns a plain Hotspot into a managed guest network.

In this guide I connect the Hotspot from the previous video to User Manager, all on the same router:

- Install the user-manager package and reboot.
- Point the Hotspot server profile at RADIUS.
- Register the router in User Manager with a shared secret.
- Build a 24-hour guest plan: 100 GB of data, 8 Mbps download, 4 Mbps upload.
- Create a user, assign the plan, and test the login from a phone.
- Kick a user out, stop cookie login from bringing them back, and check whether local users still work.

## Your Values

Every value below is an example. Replace it with your own. The video uses simple demo values for the shared secret and the password. Do not copy those onto a real network.

- Router: the same hAP ax lite from the Hotspot setup video, ARM CPU, RouterOS 7, license level 4.
- Hotspot: hotspot1 on wifi1, server profile hsprof1, already working from the previous video.
- RADIUS server address: 127.0.0.1, the loopback address, because the same router hosts User Manager.
- Shared secret: a long random secret, identical on both sides.
- Router name in User Manager: local-hs.
- Profile: one day, validity 24h, Starts When set to First Auth.
- Limitation: one day-100 GB-8 Mbps, with 100 GB of data transfer, 4 Mbps upload, and 8 Mbps download.
- Test user: a username and a strong password of your own, with Shared Users set to 2.
- Interim Update: 5 minutes, optional.

## Before You Start

You need a working Hotspot, WinBox on your PC, and a phone to test with. If you have no Hotspot yet, build one first with the setup guide linked below. The router in this guide is the same one from that video.

Four facts from the MikroTik manual matter before you start. User Manager is an optional package, and it runs on most MikroTik routers except those with a SMIPS CPU. The number of active sessions depends on your RouterOS license level: level 4 allows 20 simultaneous sessions and level 5 allows 50. The database lives on the router, so check your free disk space before you install it. And you have two ways to run it: on the same router that serves the Hotspot, as in this guide, or on a separate router or CHR, in which case you point RADIUS at the IP address of the User Manager server.

## Check the Router First

Open System, then Resources, and check the CPU architecture. This router is ARM, so the package will install. Then open System, then License, and check the license level. This router is level 4, so User Manager allows up to 20 simultaneous active sessions here. If you plan to manage Hotspot networks for hotels, hospitals, or universities, consider this limit. The official way past it is a higher license level: level 5 raises the limit to 50.

## Install the User Manager Package

**Step 1: Enable the package.** Open System, then Packages. The list shows the packages on this router. Select user-manager, click Enable, then Apply Changes, then OK. The router reboots. When it comes back up, the package is installed and a User Manager menu appears in WinBox.

## Point the Hotspot at RADIUS

**Step 2: Enable RADIUS on the Hotspot profile.** Open IP, then Hotspot. The Servers tab shows the active hotspot1 server with the hsprof1 profile. Go to the Server Profiles tab, open hsprof1, and go to the RADIUS tab. Check Use RADIUS and click OK. If you want accounting updates while users are online, you can also enable Interim Update and set it to 5 minutes, which suits most networks. The Hotspot now asks a RADIUS server before it lets anyone in.

**Step 3: Add the RADIUS server in RouterOS.** Open RADIUS and click New. Check the Hotspot service, since this entry is only for Hotspot. In the Address field, enter the IP address of the router that hosts User Manager. Here that is the loopback address, 127.0.0.1. Enter the shared secret, the same value you will use on the User Manager side, and keep the default authentication and accounting ports. Click OK. The RADIUS server record appears in the table.

Then open RADIUS, then Incoming. Accept should be checked, and the default CoA port on MikroTik is 3799. If you change it here, use the same value in User Manager. Click OK. The RouterOS side is done.

## Enable User Manager and Add the Router

**Step 4: Turn User Manager on.** Open User Manager, then Settings. Check Enabled and check Use Profiles. The authentication and accounting ports are shown here. Click OK. User Manager is now enabled on this router.

**Step 5: Register the router.** Still in User Manager, click New to add a router. Give it a name, for example local-hs. The address is the loopback address again. You can also use any static address on your interfaces, but never a dynamic one: if the address changes, the connection between the RADIUS server and the router breaks. Enter the same shared secret as before and keep the default CoA port. Click OK. Hotspot and User Manager are now connected. Think of them as two separate network components that you just introduced to each other, even though they live on the same box.

## Build the 24-Hour Plan

**Step 6: Create a profile.** A profile is a category of users with its own settings. Open the Profiles tab and click New. Name it one day, set the validity to 24h, and set Starts When to First Auth. That means the 24-hour timer starts the first time the user logs in to the Hotspot, not when you create the account. Click OK. You can create more profiles the same way, for example one for a week of usage.

**Step 7: Create a limitation and link it.** Open the Limitations tab and click New. Name it one day-100 GB-8 Mbps. Set the data transfer limit to 100 GB, the upload limit to 4 Mbps, and the download limit to 8 Mbps. Click OK. Then open Profile Limitations, click New, select the profile and the limitation, and click OK. The plan now has its limits attached.

## Create a User and Assign the Plan

**Step 8: Create the user.** Open the Users tab and click New. Set a username and a strong password. Shared Users controls how many devices one account can connect at once. Set it to 2 if one guest connects with a phone and a laptop, for example. Click OK. There are no active sessions for this user yet.

**Step 9: Assign the profile.** Open the User Profiles tab and click New. Select the user, then select the profile, and click Apply. The state shows Waiting, with no end time, because the user has not connected yet. The account is ready.

## Test It from a Phone

**Step 10: Log in and check both sides.** On the phone, connect to the Hotspot Wi-Fi and open the login page. Log in with the new username and password. Back in WinBox, open IP, then Hotspot, then the Active tab. The user is online, and the R flag next to the entry shows this is a RADIUS user. The entry lists the assigned IP address, uptime, idle time, and the RX and TX rates.

Open User Manager, then the Users tab. There is one active session for this user. Open User Profiles and the state has changed from Waiting to Running, and now it has an end time. The 24-hour timer is running. The whole chain works: Hotspot asks RADIUS, User Manager checks the account, and the plan limits apply.

## Kick a User and Stop Cookie Login

**Step 11: Remove the user.** In the Hotspot Active tab, select the user and click Remove. The user is logged out. But there is a catch: the Hotspot login page can log the user back in automatically through a cookie. To stop that, open the hsprof1 server profile, go to the Login tab, and disable Cookie. Now the kicked user has to log in again with a username and password.

## Do Local Users Still Work?

Yes, and this is the part to be careful about. After connecting the Hotspot to User Manager, reconnect to the Wi-Fi and log in with one of the local Hotspot users from the previous video. It logs in fine, and the Active tab shows it as a local user. The priority is with the local account.

That means if the same username exists both as a local Hotspot user and as a User Manager user with a different password, the local account wins. The RADIUS password is never even checked. Keep your usernames unique across both places, or you will get login failures that look like a RADIUS problem but are not.

## Honest Limits

This setup is a single-router lab, and it shows. The 20-session limit on a level 4 license is real, and a hotel with more guests needs a higher license or a separate User Manager server. The database grows with users and sessions, so a router with a small disk needs watching. The login page is still the default MikroTik page; customizing it is a separate job, covered in an earlier video. And User Manager has more scenarios than this guide shows: more profiles, more limitations, vouchers, and accounting reports. If you want those, say so in the comments and I will make videos about them.

## Final Thoughts

Local Hotspot users are fine for one small network. User Manager is what turns a Hotspot into a service: one user database, plans with real expiry, limits that actually apply, and a session list you can read. The setup is four moves: install the package, point the Hotspot at RADIUS, introduce the two sides to each other, and build a plan. The test is what proves it: a phone logs in, the R flag appears, the timer starts, and the limits hold. From here the interesting work starts: more plans, more routers, and one User Manager for all of them.

## Links

[MikroTik User Manager documentation](https://manual.mikrotik.com/docs/7.25/authentication-authorization-accounting/user-manager/)

[MikroTik HotSpot documentation](https://manual.mikrotik.com/docs/7.25/authentication-authorization-accounting/hotspot-captive-portal/)

[Hotspot setup guide](https://ramtin.zone/posts/mikrotik-hotspot-setup-captive-portal-for-guest-wifi/)
