# Secure Startup Office Network

A segmented network designed and simulated in Cisco Packet Tracer for a twelve-person startup. VLANs separate staff, guest, and server traffic, with a structured IP addressing plan. Guest access is time-limited through short DHCP leases, and an access control list blocks guests from internal resources. Ready for future upgrades like a firewall and a captive portal.

## Skills Demonstrated

VLANs, 802.1Q trunking, router-on-a-stick inter-VLAN routing, DHCP, IP subnetting, access control lists, network testing and troubleshooting.

## Addressing Plan

| Device | Switch port | VLAN | Network |
| --- | --- | --- | --- |
| Router | Fa0/1 | Trunk | All VLANs |
| Staff PC 1 | Fa0/2 | 10 STAFF | 192.168.10.0/24 |
| Staff PC 2 | Fa0/3 | 10 STAFF | 192.168.10.0/24 |
| Guest PC | Fa0/4 | 20 GUEST | 192.168.20.0/24 |
| Server | Fa0/5 | 30 SERVERS | 192.168.30.0/24 |

The server uses a static address, 192.168.30.10. Guests receive a one-hour DHCP lease.

## Switch Configuration

```
enable
configure terminal
vlan 10
name STAFF
exit
vlan 20
name GUEST
exit
vlan 30
name SERVERS
exit
interface range fastethernet 0/2 - 3
switchport mode access
switchport access vlan 10
exit
interface fastethernet 0/4
switchport mode access
switchport access vlan 20
exit
interface fastethernet 0/5
switchport mode access
switchport access vlan 30
exit
interface fastethernet 0/1
switchport mode trunk
end
write memory
```

## Router Configuration

```
enable
configure terminal
interface gigabitethernet 0/0/1
no shutdown
exit
interface gigabitethernet 0/0/1.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
interface gigabitethernet 0/0/1.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit
interface gigabitethernet 0/0/1.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
exit
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp pool STAFF
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
exit
ip dhcp pool GUEST
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
lease 0 1 0
exit
```

## Guest Isolation (Access Control List)

```
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
access-list 100 permit ip any any
interface gigabitethernet 0/0/1.20
ip access-group 100 in
end
write memory
```

## Testing

- Staff and guest PCs both received addresses by DHCP from their own ranges.
- Staff PCs reached each other and the router.
- A ping from the guest PC to a staff PC timed out, confirming the access list blocks guests from internal resources.

## Future Upgrades

- Add a firewall and a DMZ.
- Add a captive portal for true timed guest access.
- Add wireless access points.
