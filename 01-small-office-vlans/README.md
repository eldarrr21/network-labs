# Project 01: small office with VLANs

## Goal
To build a small office network where staff and guests are in separate VLANs. All PC's get their IP automatically through dhcp and both VLANs share 1 physical port. Also an access list makes sure guests can't rwach the staff network.

## Topology
![Topology](topology.png)

- **Router:** 2911. I chose it because it has 3 Gigabit ports by default. Gi0/1 is used and split into two subinterfaces.
- **Switch:** 2960-24TT. Fa0/1 is the trunk to the router and the other ports are used for the end devices.
- **End Devices:** 5 PC's (3 staff, 2 guest) and 1 printer
- **Cables:** Copper staright-through for all connections

## IP plan

| Network | VLAN | Subnet | Gateway | DHCP excluded | DHCP range | DNS |
| --- | --- | --- | --- | --- | --- | --- |
| STAFF | 10 | 192.168.10.0/24 | 192.168.10.1 | .0 to .9 | .10 to .254 | 1.1.1.1 |
| GUESTS | 20 | 192.168.20.0/24 | 192.168.20.1 | .0 to .9 | .10 to .254 | 1.1.1.1 |

## Devices

| Device | Type | Switchport | VLAN | IP address |
| --- | --- | --- | --- | --- |
| Router0 | 2911 | fa0/1 | 10, 20 | 192.168.10.1 (gi0/1.10) / 192.168.20.1 (gi0/1.20) |
| PC0 | PC | fa0/10 | 10 | DHCP 192.168.10.11 |
| PC1 | PC | fa0/11 | 10 | DHCP 192.168.10.10 |
| PC2 | PC | fa0/12 | 10 | DHCP 192.168.10.12 |
| PC3 | PC | fa0/13 | 20 | DHCP 192.168.20.11 |
| PC4 | PC | fa0/14 | 20 | DHCP 192.168.20.10 |
| Printer0 | Printer | fa0/2 | 10 | static 192.168.10.2 |

note: static ip's at the start of the task could be different from the dhcp addresses. and also dhcp addresses at `show ip dhcp binding` could change at restart

## Implementation:

### 1. connecting router and switch
- place a 2911 router and 2960 switch and connect gi0/1 (router) to fa0/1 (switch) with copper straight-thgrough cable
- both links should still be red becacuse router interface is shutdown by default
- go into router CLI and type `enable` for more rights
- `config terminal` for global configuration
- `interface g0/1` to config a single interface (here gi0/1)
- `no shutdown` to turn gi0/1 on and then `end` to leave interface and config
- check connection with `show ip interface brief` and see connections go green
- to have the router itnerface always on from now on save to startup-config with `copy running-config startup-config`

### 2. connecting pc's and printers to the right VLANs
- with `show vlan brief` check to which vlan all devices are connected to
- enter config mode again
- create `vlan 10` with `name STAFF` and `vlan 20` with `name GUESTS`
- connect PCs with copper straight-through to fa0/10-fa0/14 and printer to fa0/2
- now go into each devices interface and use `switchport mode access` and `switchport access vlan 10` or `20`
- check with `show vlan brief` whether all have been correctly assigned
- now remove fa0/1 from VLAN 1 as it needs to hold VLAN 10 and 20 with `switchport mode trunk`
- `show interfaces trunk` to check whether fa0/1 correctly now can access vlan 10 and 20
- optional: on fa0/1 by default vlans 1-1005 are allowed. to reduce risks cut off and only allow vlan 10 and 20 with `switchport trunk allowed vlan 10,20` to set both at once
- save again to startup-config from running-config

### 3. router on a stick
- get into the router into config
- since I want to connect both vlan 10 and 20 on 1 physical port I must split them into virtual ports:
- for vlan 10 go into `interface gi0/1.10` then `encapsulation dot1Q 10` to tell which vlan to go into and then set default gateway and subnet mask with `ip address 192.168.10.1 255.255.255.0`
- for vlan 20 do the same but replace 10 with 20
- physical interface gi0/1 doesn't have an IP address
- `show ip interface brief` to check if everything worked
- then go into each pc into ip configuration
- for ipv4 assign a unique static ip for that pc with: IP, subnet mask 255.255.255.0, gateway with .1
- for printer under config fastethernet0 IP 192.168.10.2 and mask 255.255.255.0 and under config settings gateway 192.168.10.1
- then go to pc0 and `ping 192.168.10.1` (gateway vlan10), `ping 192.168.10.2` (printer), `ping 192.168.20.1` (gateway vlan20), `ping 192.168.20.3` (pc3 for guests) to check whether packets are received correctly and not lost
- save on router and switch again to startup-config

### 4. DHCP on the router
- exclude reserved addresses first with `ip dhcp excluded-address 192.168.10.0 192.168.10.9` and `ip dhcp excluded-address 192.168.20.0 192.168.20.9`
- then create a dhcp pool for the STAFF with `ip dhcp pool STAFF` and set network `network 192.168.10.0 255.255.255.0`, defautl gateway `default-router 192.168.10.1` and dns `dns-server 1.1.1.1`
same for GUESTS with `ip dhcp pool GUESTS`; `network 192.168.20.0 255.255.255.0`, `default-router 192.168.20.1` and `dns-server 1.1.1.1`
- go to all the pc's each and switch ip configuration from static to dhcp (pritner keeps static address)
- check with `show ip dhcp pool` the pools and with `show ip dhcp binding` the new ip adresses 
- ping 1 staff address and 1 guest address again to see if it works

### 5. access list to separate guests
- plan on what to allow/deny for guest pc's. to block: guest network (192.168.20.0) accessing staff network (192.168.10.0), the direction is inbound on gi0/1.20 because that's where guest traffic enters router, to allow: allow all other traffic to their own gateway and internet
- go into router into config and go into extended list because it has to check source and destination with command `access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255` to deny guest network access to staff network and `access-list 100 permit ip 192.168.20.0 0.0.0.255 any` to allow guest network into any other network (deny comes first, so traffic to the staff network is blocked before it reaches the permit line), note: this is more secure than `access-list 100 permit ip any any` since it also checks first for ip imitation which with any any wouldn't get checked
- access lists use wildcard mask `0.0.0.255` so contrary of `255.255.255.0`
- apply to `interface gi0/1.20` with `ip access-group 100 in`
- `do show access-lists` to see if it worked correctly
- test out by going onto guest pc and doing `ping 192.168.10.10` (PC1), `ping 192.168.20.1` (guest gateway), `ping 192.168.10.1` (staff gateway) -> only `ping 192.168.20.1` should go through the others should show host unreachable
- test by going onto staff pc and doing `ping 192.168.20.10` -> should give request timeout
- `show access-lists` should now show 12 matches for the deny line and 4 matches for the permit line
- save again to startup-config

## Problems & Solutions

**Physical**
- I used the autoamtic cable first and it picks the first free ports by itself which aren't alway the options I want. Solution: use copper straight-through and select ports manually
- after connecting gi0/1 and fa0/1 both links were red since router interfaces are shutdown by default. Solution: `no shutdown` on gi0/1

**CLI**
- I didn't know the commands and tried config in user mode. Solution: learn modes `>` user, `#` privileged, `(config)#` global, `(config-if)#` interface and use `?` to get help from the CLI which guides you very good to what I can and can't do
- i only saw `shutdown` when I wanted to turn the router interface on from the CLI after typing `?`. Solution: `no` reverses a command so `no shutdown` turned the interface on
- `switchport?` only completes the word without a space and `switchport ?` with a space suggests the next possible keyword
- in config mode `show` doesn't work. Solution: to list something while not leaving config mode use `do show ...`
- `show interfaces` gives too much info. Solution: for an overview use `show vlan brief` or `show ip interface brief`
- `exit` goes up one level only while `end` leaves config mode completely

**VLANs**
- access ports are for end devices (one VLAN) and trunk ports are for links between network devices (multiple VLANs)
- I wanted to allow only VLAN 10 and 20 on the trunk and used `switchport trunk allowed vlan 10` and then `switchport trunk allowed vlan 20` but the second command overwrote the first one and only VLAN 20 was allowed. Solution: set both at once with `switchport trunk allowed vlan 10,20` or add VLAN 10 again with `switchport trunk allowed vlan add 10`

**Router on a stick**
- on the second subinterface I forgot to set `encapsulation dot1Q 20` before setting the IP so the IOS refused it.
- first I entered `ip address 192.168.10.0` without a mask. The mask was missing and .0 is the network address and cannot be assigned to a device

**IP addresses on devices**
- the network address identifies the whole subnet, the IP address is the address of one device and the subnet mask (255.255.255.0) says how big the network is
- the printer couldn't be pinged from PC0 even though both were in VLAN 10. Troubleshooting: switchport was in the right VLAN but the printers MAC address didn't show up in `show mac-address-table`, so the problem had to lie with the printer. Solution: The printer was assigned the wrong IP 192.168.10.1 (default gateway) so changing it to 192.168.10.2 made it work

**DHCP**
- `ip dhcp excluded-address 192.168.10.0-192.168.10.9` was invalid. A range is written as low address, space, high address
- I first excluded the single addresses one by one and also excluded the PCs static IPs which wasn't needed once they use DHCP so I removed them with `no`
- I first set DNS servers that do not exist (10.10.10.10 and 20.20.20.20) and changed them to 1.1.1.1.
- after switching to DHCP I pinged PC3's old static address 192.168.20.3 and it failed because the PCs had new addresses. Soltion: always check `show ip dhcp binding` first.

**Access list**
- I first sued 255.255.255.0 as wildcard but with that rule it would never match my PCs. Solution: use correct wildcard for /24 0.0.0.255
- after applying the access list a staff pc pinged a guest PC even though the request reaches the guest PC the reply from the guest PC is blocked by the deny line. I left it like this because staff PCs don't need to reach the guest devices in this scenario

## Lessons learned
- to plan the IP addresses first (gateway, static devices, DHCP range) and write them down. Most of my problems were wrong or conflicting addresses
- Use `?` and the `show` commands after every step instead of guessing
- documenting while working and not afterwards helps A LOT so I don't forget mistakes and also notes help me for further actions later on

## possible improvements
- change native VLAN on the trunk from VLAN 1 to an unused VLAN
- set hostnames and passwords on router and switch for further security

## Files
- `01-smallofficeVLAN.pkt`
- `topology.png`