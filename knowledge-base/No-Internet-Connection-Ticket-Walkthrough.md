# No Internet Connection: Help Desk Ticket Walkthrough

**Type:** Practice scenario (Beyond The Help Desk community, Weekly Challenge, Week 1)
**Date:** December 2026

## Scenario
A user calls and says "my internet isn't working." That is all the information I have.

## 1. Questions I ask first
- What is your name, contact number, location, and device?
- Is it wired or wireless? (to know if the problem is the cable or router, or the device or Wi-Fi)
- Is it all websites or just one? Do you see any error message?
- When did it start, and did anything change?
- Is anyone else having the same problem? (one user or a wider outage)

## 2. User's end vs. network end
On the user's end I check first: Wi-Fi is on, airplane mode is off, the cable is plugged in, and the adapter is enabled.

Then I open Command Prompt, type `ipconfig /all`, and check that the IP address is assigned by DHCP. An address starting with 169.254 means no reply from DHCP.

Then I ping in layers:
1. Default gateway fails: local network, cable, or router problem.
2. `ping 8.8.8.8` fails: internet or ISP side problem.
3. `ping 8.8.8.8` works but `ping google.com` fails: DNS problem, because DNS is what turns a website name into an IP address. I can confirm with `nslookup google.com`.

I also compare with another device on the same network. If it works there, the problem is the user's device. If it fails there too, it is the network.

## 3. How I document the ticket
- Summary: User cannot access the internet
- User, contact, and location:
- Device and connection type:
- User's words: "My internet isn't working," started at (time)
- Steps taken and results: (each check and what I saw)
- Status: Resolved or Escalated
- Escalated to:

## 4. When I escalate and to who
I escalate to the network administrator (Tier 2) when the gateway or internet pings fail, when DHCP gives no address, or when several users are affected (in that case, right away). If the problem is on the user's end but I cannot fix it, such as a faulty network port or hardware, I send it to the hardware or desktop support team. I include my notes so nobody has to repeat my work.

## Lesson learned
Test in layers (device, local network, internet, DNS) so I can tell exactly where the connection breaks.
