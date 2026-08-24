# types of networks
1) Bus Topology :
```
      [node]            [node]
        |                 |
------------------------------
    |            |
  [node]       [node]
```
> [!NOTE]
> Used in CDMA (calling technology)

- cheapest to implement
- relies on one cable for communication (entire network down if damaged)
- mode devices = network congestion

2) Ring Topology
```
    [node]---[node]
  /                 \
[node]            [node]
  |                  |
[node]            [node]
    \               /
    [node]---[node]
```
- congestion
- want to add node = can break network down
- no central device
- each node is connected to adjacent node using one cable

3) Star Topology
```
     [node]   [node]
        \      /
         \    /
[node]----[hub]-----[node]
          /    \
         /      \
      [node]   [node]
```
- easy to add and remove nodes
- resistant to physical damage

4) Mesh 
- cable needed formula : $fraq{n(n - 1), 2}$
- used in military, telecom



# IP Address
IP address is internet protocol address is unique numbered label assigned to each device connected to the network

## Components of ip address: 
- Network Portion: identifies the network to which the device belongs 
- Host Portion: identifies the device in the network
- Subnet Mask: which part of address is of network and which is of host

## types of IP address:
- based on addressing scope:
    - public ip:
        - assigned to every device in network
        - assigned by ISP
    - private ip:
        - these are not routable int the network
        - if want to connect use NAT (network address translator)

- based on ip version:
    - IPv4: 
        - 4 octates (1 octave = 1 byte); 32 bit
        - octal represenation (8 base)
        - dot (.) seperated
        - can support 4 million addresses
        - eg: 255.255.255.255
    - IPv6: 
        - 8 octates (1 octave = 2 byte); 128 bits
        - hexal represenation (16 base)
        - colon (:) seperated
        - eg: 2001:0DC8:001:001:001:001:001:001

- based on assignment
    - Static  : Permanently assigned to device; device that needs constant address
    - Dynamic : Temp address; changes on reassignment by DHCP

- based on function:
    - Unicast   : one device -> one specific reciever; identify by unique ip address
    - Multicast : one device -> multple selected recievers; only devices that have joined the group will recieve the data
    - Broadcast : one device -> all devices; anyone can recieve; address resolution protocol
    - Anycast   : one device -> the nearnest reciever (in terms of network distance); eg: CDN, CDNA

## Classes of IP Addresses

Class A [ 0 prefix ][    suffix       ] : total connections: 2^21; networks: 2^7-2
Class B [  10 prefix   ][  suffix     ] : total connections: 2^30; networks: 2^7-2
Class C [    110 prefix     ][ suffix ] : total connections: 2^29; networks: 2^21
Class D [          1110 prefix        ] : multicast
Class E [         11110 prefix        ] : reserved for future case

Class | Prefixes | First Byte
----- | -------- | ----------
A |   n = 8 bits |   0 to 127
B |   n = 16 bits |  128 to 191
C |   n = 24 bits |  192 to 223
D |   Not Applicable |  224 to 239
E |   Not Applicable |   248 to 255

# sub-netting (sub networking)
- process of dividing large ip network of subnets each devices efficiently improving network performance security, manintainbility
- all dept share the same network 

- without subnetting: only 80 ip addrs are used leaving 176 unused
- with subnets: 
    network is divided into three smaller subnets
    - each dept recieves only the ips it needs
    - departments are logically isolated

# Transmission Mode
- direction of the data flow b/w a---b
- types of transmission mode
    1) simplex               : one direction
    2) duplex                : two direction: ⇌
        - half duplex        : data can flow in both directions; but only one direction at a time
                               eg: walkie talkie, fax machine
        - full duplex        : data can flow in both directions at the same time
                               eg: telephone calls, internet browsing

# Analogue vs Digital signals
- Analogue Signal: continous that varies smoothly over time, represented by continous wave
    - eg: traditional telephone lines, human voice, analogue clock

- Digital Signal: discrete signal that represents data using series of binary values (0, 1)
    - eg: lan cables, computers and smartphones, digital clocks

## Secure and reliable communication
- Browser does not throw data at the server with no reason
- It first establish a trush and readyness check
- TCP three way handshake
1. SYN — Synchronize
  - Client sends a SYN packet to the server.
  - It requests to start a TCP connection and synchronizes sequence numbers.
2. SYN-ACK — Synchronize + Acknowledge
  - Server responds with SYN-ACK.
  - SYN = server synchronizes its sequence number.
  - ACK = server acknowledges the client's SYN.
3. ACK — Acknowledge
  - Client sends an ACK back.
  - This acknowledges the server's SYN.
  - The TCP connection is now established.

# IP ADDRESS
IP addr is internet protocol addr is unique numbered label assigned to each device connected to the network

## Components of ip addr: 
- Network Portion: identifies the network to which the device belongs 
- Host Portion: identifies the device in the network
- Subnet Mask: which part of addr is of network and which is of host

## types of IP addr:
- based on addressing scope:
    * public ip:
        - assigned to every device in network
        - assigned by ISP
    * private ip:
        - these are not routable int the network
        - if want to connect use NAT (network address translator)

- based on ip version:
    * IPv4: 
        - 4 octates (1 octave = 1 byte); 32 bit
        - octal represenation (8 base)
        - dot (.) seperated
        - can support 4 million addresses
        - eg: 255.255.255.255
    * IPv6: 
        - 8 octates (1 octave = 2 byte); 128 bits
        - hexal represenation (16 base)
        - colon (:) seperated
        - eg: 2001:0DC8:001:001:001:001:001:001

- based on assignment
    * Static: permanently assigned to device; device that needs constant addr
    * Dynamic: Temp addr; changes on reassignment by DHCP
- based on function

# Wi-Fi: Wireless Fidelety
- wireless local area network
- 2.4Ghz - 5Ghz
- range: ~30m
- power n speed: multi Gigabits per second

# Bluetooth
- short range wireless tech
- 2.4Ghz
- low power consumption
- even low in BLE (bluetooth low power)
- range: ~10m
- speed: 1-3Mb/s
- use-case: wireless headphone, smart watches, keyboard / mouse

# Cellular Networks
- 3G, 4G \ LTE, VoLTE, 5G
- WAN
- working area divided into small blocks called cells every cell having its base station (cell tower)
- 
