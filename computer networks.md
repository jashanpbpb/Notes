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

```
Class A [ 0 prefix ][    suffix       ] : total connections: 2^21; networks: 2^7-2
Class B [  10 prefix   ][  suffix     ] : total connections: 2^30; networks: 2^7-2
Class C [    110 prefix     ][ suffix ] : total connections: 2^29; networks: 2^21
Class D [          1110 prefix        ] : multicast
Class E [         11110 prefix        ] : reserved for future case
```

| Class | Prefixes       | First Byte |
|-------|----------------|------------|
| A     | n = 8 bits     | 0 to 127   |
| B     | n = 16 bits    | 128 to 191 |
| C     | n = 24 bits    | 192 to 223 |
| D     | Not Applicable | 224 to 239 |
| E     | Not Applicable | 248 to 255 |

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
    1. simplex               : one direction
    2. duplex                : two direction: ⇌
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

### TCP three way handshake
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

# Basic security concerns
- Eavesdropping (sniffing)
  * wifi not protected with password;  
- evil twin
  * same ssid as the authentic one;
- man in the middle attack

# cloud computing
## concept of cloud computing
- Cloud computing is the delivery of computing services 
- eg: servers, storage, database, networking, software and analytics
- Internet services on the network are called the cloud
- In simple terms instead of storing files or running programs on your own device, you use remote servers hosted by a provider

## Idea behind the concept 
  - **on-demand**: resources (storage, computing power) can be accessed any time from anywhere with an internet connection
  - **shared resources**: a pool of computing resources is shared among many users (imp: multi-tenanacy)
  - **remote servers**: data and applications live on data centers owned by cloud providers, not on your personal device
  - **pay as you go**: most cloud services charge based on usage
  
## tradional computing vs cloud computing
- traditional computing 
  1. data stored on local hardware / servers
  2. requires buying and maintaining hardware
  3. limited by local device storage
  4. access only from the device
 
- cloud computing
  1. data stored on remote servers (via internet)
  2. no need to own physical hardware
  3. scalable - expand resources as needed
  4. access from any device from anywhere

## benefit of cloud computing
1. cost saving
2. scalability
3. accessbility
4. automatic updates
5. disaster recovery / backup
6. colaborating
7. security
8. environmentaly friendly (*questionable*)
9. flexibily and mobility

## popular cloud storage providers
these are customer / business spacing tools that can use cloud computing to let users store, sync, and share files online
1. Google Drive:
  - provider: google
  - function: cloud based file storage
  - key features: 
    * can see all your data and do whatever they want
    * free storage 15GB
    * integrated with google docs, sheets, slides
    * file sharing via sharable links

2. Dropbox:
  - provider: dropbox inc.
  - function: file hosting and syncronization services
  - key features:
    * simple drag and drop
    * file versioning
    * smart sync
    * third party app intregration 

3. one drive
4. icloud
5. amazon drive
6. mega
7. box
8. litterbox

## basic types of cloud services
- its divided into three main models 
  1. IaaS: Infra as a service
    * provides virtulized computing infrastructure - servers, storage, networking
    * what user manages: operating system, middleware, runtime app, data 
    * best for: companies, scalable infrastructure 
    * example: AWS EC2, Microsoft Azure, Google compute engine

  2. PaaS: platfrom as a service
    * provides a platform allowing users to build, test and deploy applications without worrying about infrastructure
    * what user managers: applications and data only
    * best for: developers who want to focus on programming without managing servers
    * example: google app engine, microsoft azure app service, heroau

  3. SaaS: software as a service
    * delivers fully function software, application over the internet
    * what user manages: just their data / usage
    * best for: end users, businesses who want ready to use software
    * example: google workspace, dropbox, netflix, microsoft 365

# Networking tools / Troubleshooting commands:
1. ping:
  (man page:) description
    ping uses the ICMP protocol's mandatory ECHO_REQUEST datagram to elicit an ICMP ECHO_RESPONSE from a host or gateway. ECHO_REQUEST datagrams (“pings”) have an IP and  ICMP  header,  followed  by  a  struct
    timeval and then an arbitrary number of “pad” bytes used to fill out the packet.

    ping works with both IPv4 and IPv6. Using only one of them explicitly can be enforced by specifying -4 or -6.

    ping can also send IPv6 Node Information Queries (RFC4620). Intermediate hops may not be allowed, because IPv6 source routing was deprecated (RFC5095).

  - send data packets and check time taken and how many bytes are sent 
  - whether a host is reachable and measures round trip time

2. tracepath:
  (man page:) description
     It  traces  the  network  path to destination discovering MTU along this path. It uses UDP port port or some random port. It is similar to traceroute. However, it
     does not require superuser privileges and has no fancy options.

     tracepath -6 is a good replacement for traceroute6 and classic example of application of Linux error queues. The situation with IPv4 is worse, because  commercial
     IP  routers do not return enough information in ICMP error messages. Probably, it will change, when they are updated. For now it uses Van Jacobson's trick, sweep‐
     ing a range of UDP ports to maintain trace history.

3. tracert ('traceroute' in unix):
  (man page) description:
    traceroute tracks the route packets taken from an IP network on their way to a given host. It utilizes the IP protocol's time to live (TTL) field and attempts to elicit an ICMP TIME_EXCEEDED response from
    each gateway along the path to the host.

    traceroute6 is equivalent to traceroute -6

    The only required parameter is the name or IP address of the destination host .  The optional packet_len‘gth is the total size of the probing packet (default 60 bytes for IPv4 and 80 for IPv6). The  speci‐
    fied size can be ignored in some situations or increased up to a minimal value.

    This  program  attempts to trace the route an IP packet would follow to some internet host by launching probe packets with a small ttl (time to live) then listening for an ICMP "time exceeded" reply from a
    gateway.  We start our probes with a ttl of one and increase by one until we get an ICMP "port unreachable" (or TCP reset), which means we got to the "host", or hit a max (which defaults to 30 hops). Three
    probes (by default) are sent at each ttl setting and a line is printed showing the ttl, address of the gateway and round trip time of each probe. The address can be followed by additional information  when
    requested. If the probe answers come from different gateways, the address of each responding system will be printed.  If there is no response within a certain timeout, an `*` (asterisk) is printed for that
    probe.

    After  the  trip  time,  some additional annotation can be printed: !H, !N, or !P (host, network or protocol unreachable), !S (source route failed), !F (fragmentation needed), !X (communication administra‐
    tively prohibited), !V (host precedence violation), !C (precedence cutoff in effect), or !<num> (ICMP unreachable code <num>).  If almost all the probes result in some kind of unreachable, traceroute  will
    give up and exit.

    We  don't  want  the  destination host to process the UDP probe packets, so the destination port is set to an unlikely value (you can change it with the -p flag). There is no such a problem for ICMP or TCP
    tracerouting (for TCP we use half-open technique, which prevents our probes to be seen by applications on the destination host).

    In the modern network environment the traditional traceroute methods can not be always applicable, because of widespread use of firewalls.  Such firewalls filter the "unlikely"  UDP  ports,  or  even  ICMP
    echoes.   To  solve this, some additional tracerouting methods are implemented (including tcp), see LIST OF AVAILABLE METHODS below. Such methods try to use particular protocol and source/destination port,
    in order to bypass firewalls (to be seen by firewalls just as a start of allowed type of a network session).

  - maps the path your data takes
  - along the way and time to reach each one router
  - it works by sending packets with increasing TTL (time to live) values

4. ipconfig (`ifconfig` or `ip` in unix)
  - (man page) ip - show / manipulate routing, network devices, interfaces and tunnels)
  - network interfaces (ip addr)
  - your ip address
  - gateway
  - dns server
  - subnet mask

# Netwoking Troubleshooting
- these are common steps 
  1. checking cables
    * 4p4c (ethernet): Ensure the cable is fully plugged in both the device and the router (check for upstream and downstream led near rj45 connector)
  2. checking ipconfig
  3. restart device
  4. identifing connectivity issues
  5. using ping and tracert (traceroute)
  6. ping gateway
  7. ping google DNS server / ping google.com

# Networking in AI Cloud and Edge Computing
modern ai applications - from LLMs to Real time computer vision, depends on massive destrubuted infrastructure spanning 
- data hungry workloads
