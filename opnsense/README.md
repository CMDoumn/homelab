# OPNsense: a firewall and a separate lab network

**Status:** Built and tested on 2026-12-01. My older lab VMs (DC01, client01, glpi01, wsus01) are still on the home network. Moving them behind OPNsense is not done (see "Not done").

**Built:** OPNsense 26.7 (updated to 26.7.10p1) in a Proxmox VM, an isolated lab bridge, a DNS rule for my domain, one firewall rule, and an Ubuntu test VM to prove it works.

## What this project is

My Proxmox server has one network port, so I could not plug a second network into it. Instead I made an internal Proxmox bridge, `vmbr1`, with no physical port, and put OPNsense between that bridge and my home network. Anything on `vmbr1` is a "lab machine". OPNsense gives lab machines their addresses and DNS, lets them out to the internet, and blocks them from reaching my home network.

I kept the lab separate from the home network on purpose. The modem and Pi-hole keep running the home network exactly as before. Later projects, such as a Kali attack and defend lab, will aim only at machines on the lab side.

## The design

```
Home network 192.168.1.0/24  (modem 192.168.1.254, Pi-hole 192.168.1.189)
        |
  vmbr0   Proxmox bridge on the server's network port
        |
  OPNsense WAN  192.168.1.40  (fixed address)
  [ OPNsense VM: opnsense01 ]
  OPNsense LAN  10.10.10.1/24  (hands out 10.10.10.100 to .199)
        |
  vmbr1   Proxmox bridge, no physical port, no address on the server
        |
  labtest01   Ubuntu test VM, got 10.10.10.138 by DHCP
```

| Part | Setting |
|---|---|
| OPNsense VM | VM 104 `opnsense01`: 2 cores, 4 GiB RAM, 40 GiB disk on `vmdata`, installed on ZFS |
| LAN card (`vtnet0`) | on `vmbr1`, 10.10.10.1/24, DHCP 10.10.10.100 to 10.10.10.199 |
| WAN card (`vtnet1`) | on `vmbr0`, 192.168.1.40/24, gateway 192.168.1.254 |
| DNS for the lab | OPNsense's resolver (Unbound). `homelab.internal` is sent to DC01 (192.168.1.50) |
| Firewall | block lab to home network, allow lab to internet, WAN blocks unsolicited traffic by default |
| IPv6 | switched off on both cards |
| Web page | https://10.10.10.1, reachable from the lab side only |

![OPNsense dashboard after the update](images/opnsense-dashboard.png)

## How I built it

### 1. Made the lab bridge
In Proxmox I went to the server's **System**, **Network** page and created a Linux Bridge named `vmbr1` with no ports, no address and the comment `lab-internal`. Proxmox showed the pending change before I applied it, and only `vmbr1` was added. `vmbr0` was not touched.

![The two bridges in Proxmox](images/proxmox-bridges.png)

### 2. Downloaded and checked the OPNsense ISO
I downloaded the OPNsense 26.7 DVD image (the right one for a VM). I worked out its SHA-256 hash on my PC with `certutil -hashfile <file> SHA256` and compared it with the hash published by OPNsense. They matched. I did not check the signature file (see "Limits").

### 3. Created the VM
I uploaded the ISO to Proxmox and created VM 104, `opnsense01`: 2 cores (CPU type `host`), 4096 MiB RAM, a 40 GiB VirtIO Block disk on `vmdata`, and the default machine type and BIOS. The first network card (`net0`) is on `vmbr1` and is the lab side. The second (`net1`) is on `vmbr0` and is the home side. The Proxmox firewall option is off on both. I picked the sizes from the OPNsense hardware page. The server has about 31 GiB of RAM and my other VMs already reserved 18 GB, so 4 GiB fit.

![The opnsense01 VM's hardware in Proxmox](images/proxmox-opnsense-hardware.png)

### 4. Installed OPNsense
I booted the VM from the ISO, chose ZFS with a stripe on the single virtual disk, set a root password and rebooted.

### 5. Set the addresses in the console
In the console menu I set the LAN to 10.10.10.1/24 with a DHCP server (10.10.10.100 to .199) and the WAN to 192.168.1.40/24 with the gateway 192.168.1.254. I left IPv6 off on both and kept the web page on HTTPS. From the console I pinged the modem, `1.1.1.1` and `example.com`, and each got 3 of 3 replies. I took a Proxmox snapshot, `after_install`.

### 6. Reached the web page from the lab side
The lab bridge has no way in from the home network, so I temporarily moved `client01` onto `vmbr1`. It got 10.10.10.159 from OPNsense and opened https://10.10.10.1. I moved it back at the end.

### 7. Changed the WAN setting
OPNsense's WAN blocks private address ranges by default, but my WAN is inside my home network's private range, so I unticked **Block private networks**. I left **Block bogon networks** ticked.

### 8. Set up DNS
In Unbound I unticked **Use System Nameservers**, so it looks names up itself instead of passing everything to the modem. Then I added a Query Forwarding rule that sends `homelab.internal` to DC01 (192.168.1.50). From `client01`, `nslookup wsus01.homelab.internal 10.10.10.1` returned 192.168.1.55, and `example.com` still resolved. Snapshot: `after_dns`.

![The homelab.internal forwarding rule](images/opnsense-unbound-forwarding.png)

### 9. Built a lab test VM
I needed a machine that lives only on the lab side. I installed Ubuntu Desktop 24.04.5.1 as VM 105, `labtest01`: 2 cores, 4 GiB RAM, 30 GiB disk on `vmdata`, one network card on `vmbr1`. I chose 24.04 because Ubuntu 26.04 lists a higher memory requirement (6 GB when I checked), which would have left too little RAM. I checked the ISO's SHA-256 against Ubuntu's published `SHA256SUMS` file, and I gave Proxmox the same hash when uploading so it rechecked the file on the server.

![labtest01 got its address and DNS from OPNsense](images/labtest01-network.png)

### 10. Measured the lab before the rule
From `labtest01`, `ping -c 3 1.1.1.1` and `ping -c 3 192.168.1.254` (my modem, on the home network) both returned 3 of 3 replies. So by default a lab machine could reach my home network. That is what the rule is for.

### 11. Wrote the firewall rule
I made an alias `HOME_NET` (192.168.1.0/24). Then on the LAN I added a rule: block, IPv4, any protocol, source `LAN net`, destination `HOME_NET`, logging on. New rules land below the existing ones and OPNsense uses the first rule that matches, so I moved it above the two default allow rules and applied the changes.

![The HOME_NET alias](images/opnsense-alias-home-net.png)

![The block rule above the two default allow rules](images/opnsense-lan-rules.png)

### 12. Proved lab to home is blocked
From `labtest01`, `ping -c 3 192.168.1.254` now returned 100% packet loss. In **Firewall**, **Log Files**, **Live View**, each ping showed as a `block` on the LAN, labelled with my rule's description.

![Pings from the lab to the home network blocked](images/opnsense-log-lab-to-home-blocked.png)

### 13. Proved lab to internet still works
`ping -c 3 1.1.1.1` from `labtest01` returned 3 of 3 replies with the rule in place.

### 14. Proved home to lab is blocked
Home machines do not know the lab network exists, so I gave one home VM, `wsus01`, a temporary route: `route add 10.10.10.0 mask 255.255.255.0 192.168.1.40`. It has no `-p`, so it is not saved. `ping 10.10.10.138` from `wsus01` timed out, and the OPNsense log showed the pings arriving on the WAN and being blocked by the default deny rule. I removed the route afterwards with `route delete 10.10.10.0` and checked it was gone.

![Pings from the home side blocked at the WAN](images/opnsense-log-home-to-lab-blocked.png)

### 15. Updated and tidied up
I updated OPNsense from 26.7 to 26.7.10p1 (103 packages, 335 MiB, one reboot). Then I checked again that the WAN address, the block rule and the lab's internet access were all unchanged. I ejected the install discs from both VMs, set OPNsense to start at boot, deleted the Ubuntu ISO from the server, and moved `client01` back to `vmbr0`.

Snapshots on `opnsense01`: `after_install`, `after_dns`, `after_firewall_rule`, `after_wan_fix`, `after_update_26_7_10`. On `labtest01`: `after_install`. They live on the same drive as the VMs, so they are not backups.

## How I checked it

| What I checked | How | Expected | What I saw |
|---|---|---|---|
| Lab VM gets an address from OPNsense | `ip -4 -br addr`, `ip route` on `labtest01` | 10.10.10.x, gateway 10.10.10.1 | 10.10.10.138/24, default via 10.10.10.1, `proto dhcp` |
| DHCP hands out OPNsense as DNS | `resolvectl dns` | 10.10.10.1 | 10.10.10.1 |
| Lab name resolves through OPNsense | `resolvectl query wsus01.homelab.internal` | 192.168.1.55 | 192.168.1.55 |
| Public name resolves | `resolvectl query example.com` | an address | resolved |
| Lab to home, before the rule | `ping -c 3 192.168.1.254` | replies | 3 of 3 |
| Lab to home, after the rule | same ping, plus Live View | no replies, `block` rows | 100% loss, `block` rows on the LAN |
| Lab to home, after reboot and update | same ping | still blocked | 100% loss |
| Lab to internet, after the rule | `ping -c 3 1.1.1.1` | replies | 3 of 3 |
| Home to lab | temporary route on `wsus01`, `ping 10.10.10.138`, Live View | timeout, WAN `block` rows | timed out, `block` rows on the WAN |
| WAN address after reboot | console menu line, `ps ax \| grep "[d]hclient"` | 192.168.1.40, no DHCP client | 192.168.1.40, nothing running |
| Version after update | dashboard | 26.7.10p1 | 26.7.10p1-amd64 |

## What went wrong

- **My first DNS test never asked OPNsense.** `client01` uses DC01 for DNS, so `nslookup` went to DC01. I reran it naming the server, `nslookup <name> 10.10.10.1`. A test that does not name the server under test proves nothing.
- **The first network card was set to the wrong bridge.** I typed `vmbr0` where `vmbr1` was needed. Reading the line back caught it before the VM started.
- **The WAN address drifted from 192.168.1.40 to 192.168.1.190.** My first home-to-lab test failed: `wsus01` could not find 192.168.1.40 (`Destination host unreachable`), and a `tracert` showed its traffic going to the modem. Then the firewall log showed OPNsense's own address as 192.168.1.190, and `ifconfig vtnet1` listed only that one address. The console menu said the WAN was static, and the saved setting said 192.168.1.40, so the card and the setting disagreed. Saving and applying the setting changed nothing. `ps ax | grep "[d]hclient"` then showed a DHCP client running on `vtnet1`. A reboot cleared it, and the address came back as 192.168.1.40 with no DHCP client running. The cause is probable but not confirmed: a leftover from the install, when the WAN starts out on DHCP. The address 192.168.1.190 is inside the modem's DHCP range, so a home device could have been given the same one. I don't know exactly when it changed.
- **Lesson:** after switching an interface from DHCP to a fixed address, reboot once, then check the live address and that nothing is still asking for another one, before taking the snapshot.

## Limits

- **Only ping was used to test the blocking.** The rule covers any protocol, but I did not test TCP or UDP traffic from the lab to the home network.
- **Home to lab was tested from one machine** with a temporary route, not from other home devices.
- **Lab machines can still reach OPNsense itself.** Its web page and DNS are open to the lab, and traffic from the firewall itself is not filtered by the LAN rules. The block rule only stops traffic passing through it to the home network.
- **IPv4 only.** IPv6 is off on both cards, so the default IPv6 rule is unused.
- **Lab to internet** was tested with ping and DNS lookups, not with web browsing from the lab VM.
- **Downloads:** I did not check the signature files. For OPNsense I compared its published checksum. For Ubuntu, the `SHA256SUMS` file comes from the same server as the ISO, so the check shows the download was not damaged, not who published it.
- **No backup.** Snapshots are on the same drive as the VMs, and I have not downloaded OPNsense's configuration backup.
- **The log times are UTC.**
- **An early reading from `client01`'s DNS settings was inconsistent**, so I used `labtest01`'s `resolvectl dns` as the proof that DHCP supplies 10.10.10.1.

## Not done

- Moving DC01, wsus01, glpi01 and client01 behind OPNsense. They are still on the home network.
- A configuration backup of OPNsense saved off the server.
- Remote access (VPN) into the lab, intrusion detection, and the Proxmox guest agent for OPNsense.
- The Kali attack and defend lab, which is the next project that will use this network.

## Sources

- OPNsense documentation, setup and hardware requirements: https://docs.opnsense.org/setup.html
- OPNsense documentation, installation: https://docs.opnsense.org/manual/install.html
- OPNsense documentation, Unbound DNS: https://docs.opnsense.org/manual/unbound.html
- Ubuntu 24.04.5.1 release files and `SHA256SUMS`: https://releases.ubuntu.com/24.04.5.1/

## Related projects

- [Proxmox server](../server/README.md): the host and the bridges this runs on.
- [Pi-hole and Unbound](../pihole-unbound/README.md): the home network's DNS, which this lab does not use.
- [Windows Server and Active Directory](../windows-server-ad/README.md): DC01 and the `homelab.internal` domain the lab forwards to.
- [Network documentation](../network-documentation/README.md): the IP plan, subnetting, network map and packet captures for all three networks.
- [Database server](../database-server/README.md): a database that records the firewall's two addresses and the lab network.
