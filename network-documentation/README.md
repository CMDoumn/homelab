# Network documentation: IP plan, subnetting, a network map and packet captures

**Status:** Written up 2026-12-08. Most addresses were read from the devices themselves that day. dc01 and glpi01 were checked in the modem's device list only, and the phone's tunnel address comes from my earlier notes. I found one gap (the Proxmox server's fixed address sat inside the modem's DHCP pool with no reservation) and added a reservation. Not done: a DNS diagram, a capture on the lab side, IPv6, and the Pi 4 (not connected yet). Updated 2026-12-14: added db01, the database server VM (192.168.1.45), which was built after this was written up. Its address was read on the VM, and its DNS setting comes from the installer and was not rechecked.

**Built:** an IP plan for three networks, subnetting worked examples, a network map, a modem reservation for the Proxmox server, and two Wireshark captures (a DHCP renewal and a DNS lookup).

## What this project is

My lab lives on three networks: the home network, the lab network behind the OPNsense firewall, and the WireGuard tunnel. Every earlier project wrote down its own addresses, so the whole picture was scattered. This project puts it in one place: an IP plan, subnetting worked out by hand, a map, and two packet captures that show the network doing what the plan says.

The rule I followed was to read each address from the device or the modem when I could, not copy it from my notes. A saved setting and the live address can disagree (the OPNsense WAN address did exactly that a week earlier). Where I could not read something directly, the table says so.

## The design

```
Internet
   |
Home modem  192.168.1.254   (DHCP server, hands out DNS 192.168.1.189)
   |
Home network 192.168.1.0/24   (DHCP pool .64 to .253)
   |
   +-- BananaCream (Pi)   192.168.1.189   Pi-hole, WireGuard
   +-- Custom PC          192.168.1.126   Wi-Fi, DHCP
   |
   +-- pve (Proxmox)      192.168.1.100   one Cat6 cable to the modem
        |
        |  vmbr0 (home side)
        +-- dc01          192.168.1.50
        +-- wsus01        192.168.1.55
        +-- glpi01        192.168.1.60
        +-- db01          192.168.1.45
        +-- client01      192.168.1.223   (DHCP)
        +-- opnsense01    WAN 192.168.1.40
                |
                |  LAN 10.10.10.1
                |
        vmbr1 (isolated lab)  10.10.10.0/24   (DHCP .100 to .199)
        +-- labtest01     10.10.10.138    (DHCP)

Phone (away from home) ---- WireGuard tunnel 10.77.0.0/24 ---- BananaCream
                            (Pi 10.77.0.1, phone 10.77.0.2)
```

| Part | Setting |
|---|---|
| Home network | 192.168.1.0/24, mask 255.255.255.0 |
| Modem | 192.168.1.254, the gateway and the DHCP server |
| Home DHCP pool | 192.168.1.64 to 192.168.1.253 (190 addresses), lease 24 hours |
| DNS handed out by the modem | 192.168.1.189 (Pi-hole), domain `lan` |
| Reservations on the modem | BananaCream 192.168.1.189 and pve 192.168.1.100 (pve added 2026-12-08) |
| Lab network | 10.10.10.0/24, OPNsense LAN 10.10.10.1 |
| Lab DHCP | dnsmasq on OPNsense, 10.10.10.100 to 10.10.10.199 (100 addresses), lease 24 hours, lab card only |
| WireGuard tunnel | 10.77.0.0/24, Pi 10.77.0.1, phone 10.77.0.2 |
| How the server connects | one 3 ft Cat6 cable from the server straight to the modem |

### The IP plan

| Network | Address | Device | How it is set | checked |
|---|---|---|---|---|
| Home | 192.168.1.254 | home modem | fixed | shown as the gateway on wsus01, client01 and my PC |
| Home | 192.168.1.40 | opnsense01, WAN side | fixed on the VM | read on the VM |
| Home | 192.168.1.45 | db01 | fixed on the VM, outside the DHCP pool, so no reservation is needed | read on the VM |
| Home | 192.168.1.50 | dc01 | fixed | modem's device list only (the name matched) |
| Home | 192.168.1.55 | wsus01 | fixed | read on the machine |
| Home | 192.168.1.60 | glpi01 | fixed | modem's device list only (the name matched) |
| Home | 192.168.1.100 | pve (Proxmox) | fixed, and reserved on the modem since 2026-12-08 | read on the server, seen in the modem's list |
| Home | 192.168.1.189 | BananaCream (Pi) | reserved on the modem | read on the Pi, seen in Static Leases |
| Home | 192.168.1.223 | client01 | DHCP, can change | read on the machine |
| Home | 192.168.1.126 | my custom PC | DHCP, can change | read on the PC |
| Lab | 10.10.10.1 | opnsense01, LAN side | fixed | read on the VM |
| Lab | 10.10.10.138 | labtest01 | DHCP, can change | read on the VM |
| WireGuard | 10.77.0.1 | BananaCream (Pi) | fixed | read on the Pi |
| WireGuard | 10.77.0.2 | phone | fixed | from my notes, not re-read |

### Where each kind of device gets DNS

| Who asks | Who they ask | Checked |
|---|---|---|
| devices that take their settings from the modem (my PC, phones) | Pi-hole, 192.168.1.189 | 2026-12-08: the modem's DHCP answer and a DNS lookup on my PC |
| Pi-hole | Unbound on the Pi itself for internet names, and dc01 (192.168.1.50) for `homelab.internal` | in the Pi-hole project, not rechecked |
| dc01 | the modem, 192.168.1.254, as its forwarder | in the Active Directory project, not rechecked |
| client01 and wsus01 | dc01 | set in earlier projects, not rechecked |
| db01 | the modem, 192.168.1.254, typed into the Ubuntu installer so it does not depend on the Pi | set in the installer, not rechecked |
| lab machines | OPNsense, 10.10.10.1, which sends `homelab.internal` to dc01 | in the OPNsense project, not rechecked |

## Subnetting

An address like 192.168.1.100/24 has two parts. The `/24` means the first 24 of its 32 bits name the network, and the last 8 name the device. The mask 255.255.255.0 says the same thing. OPNsense prints it in hexadecimal as `0xffffff00`, where each `ff` is 255. With 8 device bits there are 2⁸ = 256 addresses. The first is the network address and the last is the broadcast address, so 254 are usable.

All three of my networks are /24:

| Network | Network address | Broadcast | Usable addresses | Total |
|---|---|---|---|---|
| Home 192.168.1.0/24 | 192.168.1.0 | 192.168.1.255 | .1 to .254 (254) | 256 |
| Lab 10.10.10.0/24 | 10.10.10.0 | 10.10.10.255 | .1 to .254 (254) | 256 |
| WireGuard 10.77.0.0/24 | 10.77.0.0 | 10.77.0.255 | .1 to .254 (254) | 256 |

Two /24 networks overlap only if their first three numbers are identical. Mine are 192.168.1, 10.10.10 and 10.77.0, so none overlap. All three are inside private ranges (192.168.0.0/16 and 10.0.0.0/8), which the internet does not route.

As a paper exercise I split the home network into four /26 blocks. Two more bits go to the network part, which leaves 6 device bits, so each block has 64 addresses (62 usable) and the mask is 255.255.255.192.

| Block | Network address | Usable addresses | Broadcast |
|---|---|---|---|
| 1 | 192.168.1.0 | .1 to .62 | 192.168.1.63 |
| 2 | 192.168.1.64 | .65 to .126 | 192.168.1.127 |
| 3 | 192.168.1.128 | .129 to .190 | 192.168.1.191 |
| 4 | 192.168.1.192 | .193 to .254 | 192.168.1.255 |

The Proxmox server (.100) falls in block 2. The modem's pool starts exactly where block 2 starts (.64), and the fixed addresses .40, .45, .50, .55 and .60 are all in block 1.  I don't know whether the modem was set up that way on purpose. This was only an exercise. The home network is still one /24.

## How I built it

### 1. Checked that everything was still running
On the Proxmox server I ran `qm list` (Proxmox's tool for managing VMs). All six VMs were running. In the OPNsense shell I ran `ifconfig vtnet1 | grep "inet "`. It printed `192.168.1.40` with netmask `0xffffff00`, so the WAN address was still the fixed one. I checked because it had drifted to .190 a week earlier.

### 2. Read OPNsense's addresses
`ifconfig | grep "inet "` lists every IPv4 address on every card. OPNsense had exactly three: `127.0.0.1` (itself), `10.10.10.1` (lab side) and `192.168.1.40` (home side).

[![OPNsense's three IPv4 addresses.](https://github.com/CMDoumn/homelab/raw/main/network-documentation/images/opnsense-addresses.png)](https://github.com/CMDoumn/homelab/blob/main/network-documentation/images/opnsense-addresses.png)

### 3. Read the Proxmox server's addresses
`ip -4 -br addr` shows addresses in a short form. `-4` means IPv4 only, which also keeps the server's IPv6 address out of the output. The server had `127.0.0.1/8` and `192.168.1.100/24` on `vmbr0`, and nothing else.

### 4. Read the modem's DHCP settings
Under **Local Network**, then **LAN**, then **DHCP settings**: DHCP server on, DNS server 192.168.1.189, domain `lan`, pool 192.168.1.64 to 192.168.1.253, lease 24 hours.

[![The modem's DHCP settings: pool, lease time and DNS server.](https://github.com/CMDoumn/homelab/raw/main/network-documentation/images/modem-dhcp-settings.png)](https://github.com/CMDoumn/homelab/blob/main/network-documentation/images/modem-dhcp-settings.png)

### 5. Read the modem's Static Leases and device list
Only the Pi was reserved. The server's fixed address, 192.168.1.100, was inside the pool with no reservation. The device list also had some quirks, which I describe under "What went wrong".

### 6. Read the Windows machines
`ipconfig` shows each card's settings. wsus01 had 192.168.1.55 with mask 255.255.255.0 and gateway 192.168.1.254, and its own `hostname` command printed `wsus01`. client01 had 192.168.1.223, the same address as a week earlier. My PC (the card called **Wi-Fi 2**) had 192.168.1.126. All three used gateway 192.168.1.254.

### 7. Read the Pi's addresses
Over SSH, `ip -4 -br addr` showed `wlan0` at 192.168.1.189/24 and the tunnel card `wg0` at 10.77.0.1/24.

### 8. Read the lab test machine
`ip -4 -br addr` on labtest01 showed its card `ens18` at 10.10.10.138/24, the same address as a week earlier.

### 9. Found out what hands out the lab's addresses
In the OPNsense shell, `sockstat -4 -l -p 67` lists the programs listening on port 67, where DHCP servers listen. It showed `dnsmasq`. `ps axww | grep "[d]nsmasq"` showed how it was started (`-C /usr/local/etc/dnsmasq.conf`), and a `grep` for the lines that matter in that file showed `interface=vtnet0` and `dhcp-range=tag:vtnet0,10.10.10.100,10.10.10.199,86400`. So the lab's pool is .100 to .199, the lease is 86400 seconds (24 hours), and dnsmasq answers on the lab card only. OPNsense's own web page agrees: under **Services**, then **Dnsmasq DNS & DHCP**, then **DHCP ranges**, the list shows Interface LAN, start 10.10.10.100 and end 10.10.10.199.

[![The dnsmasq lines that set the lab's DHCP range.](https://github.com/CMDoumn/homelab/raw/main/network-documentation/images/opnsense-dhcp-config.png)](https://github.com/CMDoumn/homelab/blob/main/network-documentation/images/opnsense-dhcp-config.png)

### 10. Worked out the subnetting
I did the lab network by hand (network 10.10.10.0, broadcast 10.10.10.255, usable .1 to .254) and then the /26 split of the home network above. Both matched.

### 11. Reserved the Proxmox server's address on the modem
In the modem's **Static Leases** page I added a lease with hostname `pve`, picked the server from the drop-down of known devices, and set the address to 192.168.1.100. The modem applies it at once, with no Save button. I compared the hardware address in the drop-down with the one `ip -br link show vmbr0` printed on the server, and they matched. To undo, delete the `pve` row on the same page.

[![The modem's Static Leases list with BananaCream and pve.](https://github.com/CMDoumn/homelab/raw/main/network-documentation/images/modem-static-leases.png)](https://github.com/CMDoumn/homelab/blob/main/network-documentation/images/modem-static-leases.png)

### 12. Drew the map
I drew the map as text so it shows on GitHub without an image, and checked it against my setup. I left out the Pi 4 (not connected yet) and the household's other devices.

### 13. Caught a DHCP renewal in Wireshark
I updated Wireshark first. I left all three Npcap options unticked and did not install USBPcap, which is only for capturing USB traffic. I started a capture on **Wi-Fi 2**, filtered with `dhcp`, and ran `ipconfig /renew "Wi-Fi 2"` in a Command Prompt opened as administrator. Two rows appeared: a DHCP Request from my PC and a DHCP ACK from the modem. The ACK contained address 192.168.1.126, lease time 1 day (86400 seconds), router 192.168.1.254 and DNS server 192.168.1.189. I hid the **Packet Bytes** pane before the screenshot, because it shows hardware addresses and names in plain text.

[![The modem's DHCP answer in Wireshark.](https://github.com/CMDoumn/homelab/raw/main/network-documentation/images/wireshark-dhcp-ack.png)](https://github.com/CMDoumn/homelab/blob/main/network-documentation/images/wireshark-dhcp-ack.png)

### 14. Caught a DNS lookup in Wireshark
NordVPN overrides Pi-hole on my PC, so I disconnected it first. I filtered with `dns.qry.name contains "example.com"` and ran `nslookup example.com`. It printed `Server: pi.hole` and `Address: 192.168.1.189`. Wireshark showed four questions from my PC, each with an answer from Pi-hole. The first pair asked for `example.com.lan`, because Windows added the modem's domain `lan` to the short name. Pi-hole said "No such name" to both. The second pair asked for plain `example.com`, and Pi-hole answered both the IPv4 (A) and IPv6 (AAAA) questions. I stopped the capture and closed Wireshark without saving it, because it held a lot of my PC's traffic.

[![The DNS lookup to Pi-hole in Wireshark.](https://github.com/CMDoumn/homelab/raw/main/network-documentation/images/wireshark-dns-lookup.png)](https://github.com/CMDoumn/homelab/blob/main/network-documentation/images/wireshark-dns-lookup.png)

## How I checked it

| What I checked | How | Expected | What I saw |
|---|---|---|---|
| OPNsense WAN address | `ifconfig vtnet1 \| grep "inet "` | 192.168.1.40 | 192.168.1.40, netmask 0xffffff00 |
| All of OPNsense's IPv4 addresses | `ifconfig \| grep "inet "` | loopback, 10.10.10.1, 192.168.1.40 | exactly those three |
| Proxmox server's addresses | `ip -4 -br addr` | 192.168.1.100 on `vmbr0` | loopback and 192.168.1.100/24 only |
| Modem's DHCP settings | modem page | pool .64 to .253, 24 h, DNS .189 | the same |
| Pi's addresses | `ip -4 -br addr` over SSH | `wlan0` .189, `wg0` 10.77.0.1 | the same |
| labtest01's address | `ip -4 -br addr` | a 10.10.10.x address | 10.10.10.138/24 |
| db01's address | `ip -4 -br addr` over SSH | 192.168.1.45 on `ens18` | `ens18` at 192.168.1.45/24, read when I built it (see the database server project) |
| wsus01, client01, my PC | `ipconfig` | fixed .55; two DHCP addresses | .55 /24 gateway .254; .223; .126 |
| Lab DHCP program and range | `sockstat`, `ps axww`, `grep` on the config file, then OPNsense's DHCP ranges page | one DHCP server, .100 to .199 | dnsmasq, `interface=vtnet0`, .100 to .199, 86400 s; the page lists LAN, 10.10.10.100 to 10.10.10.199 |
| Reservation after the change | modem's Static Leases page | BananaCream and pve | both rows, with the right addresses |
| DHCP renewal | Wireshark on Wi-Fi 2 | a Request and an ACK with the pool's settings | Request and ACK: .126, 1 day, router .254, DNS .189 |
| DNS lookup | `nslookup` and Wireshark | answered by Pi-hole | `pi.hole` at 192.168.1.189, four questions answered |

## What went wrong

**The gap.** The Proxmox server's fixed address, 192.168.1.100, was inside the modem's DHCP pool, and only the Pi had a reservation. Nothing told the modem that .100 was taken. I added a reservation. After it, the modem's device list showed the name `pve` for that address, but I could not prove the modem now refuses to hand it out.

**The modem's device list was misleading in three ways.** First, it showed the same connection type for the Pi (Wi-Fi only) as for the wired server, so that column does not show how a device is connected. Second, it listed wsus01 under a random Windows-style name, while the machine's own `hostname` command printed `wsus01`. I think it remembered an old name, but I did not confirm that. Third, every fixed-address machine showed `Expires: infinity`, and the server's row still said that after the reservation. I take names and addresses from the devices themselves.

**A cut-off line.** `ps ax | grep "[d]nsmasq"` stopped at 80 columns, right at `-C /`, so the configuration file's path was missing. Adding a second `w` (`ps axww`) removed the limit.

## Limits

- **Reservation not tested:** I did not try to get another device to ask for 192.168.1.100, so I can't show that the modem now refuses it.
- **Two addresses seen only in the modem's list:** dc01 and glpi01 were not read on the machines. Their names matched.
- **One address from my notes:** the phone's tunnel address, 10.77.0.2, was not re-read.
- **DNS paths mostly not rechecked:** only my PC to Pi-hole was checked on this day.
- **Lab DHCP:** I read the main dnsmasq configuration file. It also loads extra files from `/usr/local/etc/dnsmasq.conf.d`, which I did not open.
- **Captures show one machine's traffic:** the Wireshark captures only show my PC's own traffic on Wi-Fi. There is no capture from the lab side.
- **IPv4 only:** the IP plan does not cover IPv6. The modem also announces its own IPv6 DNS server, and I don't know which devices use it.
- **The `/26` split is a paper exercise.** The home network is still one /24.

## Not done

- A diagram of the DNS paths, with each path proven by a capture.
- A packet capture on the lab side (OPNsense's lab card).
- Adding the Pi 4 once it is connected and has its own project.
- A Kali attack-and-defend machine on the lab side only.
- Moving the older VMs behind the OPNsense firewall.
- IPv6 addressing.

## Sources

- OPNsense documentation, Dnsmasq DNS & DHCP: [https://docs.opnsense.org/manual/dnsmasq.html](https://docs.opnsense.org/manual/dnsmasq.html)
- Npcap Users' Guide (installer options): [https://npcap.com/guide/npcap-users-guide.html](https://npcap.com/guide/npcap-users-guide.html)
- Wireshark wiki, capture privileges: [https://wiki.wireshark.org/capturesetup/captureprivileges](https://wiki.wireshark.org/capturesetup/captureprivileges)

## Related projects

- [Proxmox server](../server/README.md): the host that every VM here runs on.
- [OPNsense firewall and lab network](../opnsense/README.md): the firewall and the lab network behind it.
- [Pi-hole and Unbound](../pihole-unbound/README.md): the household DNS server.
- [WireGuard](../wireguard/README.md): the tunnel for remote access.
- [Windows Server and Active Directory](../windows-server-ad/README.md): dc01 and the domain.
- [Endpoint management](../endpoint-management/README.md): wsus01 and client01.
- [Custom PC](../custom-pc/README.md): the PC the Wireshark captures were taken on.
- [Raspberry Pi](../raspberry-pi/README.md): the Pi that runs Pi-hole and WireGuard.
- [Database server](../database-server/README.md): puts this IP plan into a database and answers questions about it, such as which fixed addresses sit inside a DHCP pool.
