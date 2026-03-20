<p align="center">

</p>


<h2>Video Demonstration</h2>

- ### [YouTube: Day 11 Troubleshooting Static Routes](https://www.youtube.com/watch?v=wm2JKrQG1nE)

<h2>Environments and Technologies Used</h2>

- Jeremy's IT Lab Youtube Channel
- Cisco Packet Tracer
  

  
<h2>Operating Systems Used </h2>

- Cisco IOS


<h2>Step-by-Step</h2>

<br>🔧 Network Troubleshooting Instructions (CCNA Lab)</br>

1. Confirm the Problem

Go to PC1.

Open the command prompt.

Attempt to ping PC2:

ping 192.168.3.1

Verify that the ping fails.

2. Check PC Configuration

On PC1, run:

ipconfig

Verify:

IP address

Subnet mask

Default gateway

For detailed info, run:

ipconfig /all

Test connectivity to the default gateway:

ping 192.168.1.254

If successful → PC configuration is correct.

3. Troubleshoot Router R1

3.1 Access R1

Enter privileged mode:

enable

3.2 Check Interfaces

Run:

show ip interface brief

Confirm:

Interfaces are UP/UP

IP addresses are correct

3.3 Check Routing Table

Run:

show ip route

Identify incorrect static route:

Wrong next-hop IP (e.g., 192.168.12.3 instead of 192.168.12.2)

3.4 Fix Static Route

View route in config:

show running-config | include ip route

Enter config mode:

configure terminal

Remove incorrect route:

no ip route ... (paste full incorrect command)

Add correct route:

ip route 192.168.3.0 255.255.255.0 192.168.12.2

3.5 Verify Fix

Run:

do show ip route

Confirm correct route is installed.

4. Troubleshoot Router R2

4.1 Access R2

Enter privileged mode:

enable

4.2 Check Interfaces

Run:

show ip interface brief

Confirm interfaces are correct and UP/UP

4.3 Check Routing Table

Run:

show ip route

Identify issue:

Route to 192.168.3.0/24 uses wrong interface (G0/0 instead of G0/1)

4.4 Add Correct Route (Test)

Enter config mode:

configure terminal

Add correct route:

ip route 192.168.3.0 255.255.255.0 g0/1

Check routing table:

do show ip route

Observe:

Both routes exist → load balancing occurs

4.5 Remove Incorrect Route

Find incorrect route:

show running-config | include ip route

Remove it:

no ip route ...

Verify:

do show ip route

Confirm only correct route remains.

5. Troubleshoot Router R3

5.1 Access R3

Enter privileged mode:

enable

5.2 Check Interfaces

Run:

show ip interface brief

Identify incorrect IP:

Example: 192.168.23.3 instead of 192.168.13.3

5.3 Fix Interface IP

Enter config mode:

configure terminal

Go to interface:

interface g0/0

Assign correct IP:

ip address 192.168.13.3 255.255.255.0

⚠️ Note: No need to remove old IP—it is overwritten automatically.

5.4 Verify Configuration

Run:

do show running-config

Confirm correct IP is applied.

5.5 (Optional) Check Routing Table

Run:

do show ip route

Confirm route to 192.168.1.0/24 exists.

6. Verify End-to-End Connectivity

Return to PC1.

Run:

ping 192.168.3.1

Expect:

First 1–2 pings may fail

Subsequent pings should succeed
