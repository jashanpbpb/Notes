# Introduction
- Protocol: system of rules / guidelines using same language and behaviours
- Protocol Suite: collection of related protocols.
- Architecture / Reference Model: design the specifies how various protocols of protocol Suite relate to each other and
  divide up tasks
- TCP/IP originates from ARM (ARPANET Reference Model) which was further influenced by packet-switching.
- TCP/IP architecture evolved from tech that solved interconnection of multiple different packet-switched networks
(Gateway / Router used to achieve this)
- as it interconnected networks was called catenet (as in _concatenated network_) and later called inter-network

# Architectural Principles
- TCP/IP provides bases for Internet
- Internet and WWW are NOT interchangeable. Internet provides ability to provide basic communication between computers.
  WWW is an application that uses the _Internet_ for communication
- primary goal: internet architecture should be able to interconnect multiple networks and multiple activities should be
  able to run simultaneously on the interconnected network.

# Packets, Connections and Datagrams
- Packet-Switching: dividing the data into 'chunks' (packets), sending through a network independently. Chunks from different sender can be mixed together and pulled apart later, which is called 'Multiplexing'.
- Chunks can be moved from one network switch to another on way to destination.
- Chunks are resilient to physical attacks as path of network can be changed. (unlike telephone networks)
- Incoming packets are stored in _buffer memory_ or queue and processed first-come-first-serve (FCFS) also called First-in-First-out (FIFO) (simplest method of scheduling) 
- Multiplexing types:
  1.  statistical multiplexing 
    - simplest
    - high utilization of traffic
    - low predictability
  2.  time-division multiplexing
  3.  static multiplexing (reserve certain time and resource for each connection in case of both time-division and static multiplexing.

## connection-oriented network:
  - like X.25 protocol
  - some info or `state` is stored in each switch 
  - `logical channel identifer` (LCI) or `Logical channel number` (LCN): it is small overhead information to provide index number in `state table`
  - Per-flow state is used in conjunction with LCI or LCN to determine next switch in the `Virtual Circuit`
  - Per-Flow state is established prior to data exchange
>[!Note] Flow is a Sequence of packets from source to destination; per flow state means 'state' saved on switch to identify packet flow
## Datagram
- all info about the source and destination resides in the packet itself.
- packet end and start are also contained in the packet
- aided in connectionless networks
- no need for complicated signaling protocol
- message boundaries or record markers: byte offset between one packet and another

# End-to-End Argument and Fate Sharing
- End points of communication (ie applications) must provide Error Handling, encryption, delivery acknowledgment not by low level 
- "dumb" network "smart" systems
- the actual protocol does not actually handle the Correctness and completeness of the data as what kind of data is being transmitted depends on what the application is trying to send.
- `Fate Sharing`: means info (state) to maintain active virtual connection resides in the endpoints. So error that disrupts communication will also destroy the endpoints. (communication fate depends on the endpoints) `(implemented in TCP)`

# Error Control
- dealing errors that result due to hardware problems, natural radiation, being out of range in wireless networks etc
- small no of bits are repaired by the network otherwise packet is retransmitted (NOT inside the network in IP)
- `Best-Effort delivery` adopted by Frame Relay and IP : errors and gaps in transmission is allowed 
- Errors checked using checksums and error-detected codes
- In Best-Effort delivery sender can send information at a faster rate than the receiver : so `flow control` to slow down the sender (flow control : application layer)

# Implementation
- Protocol architecture : approach to implementation
- Implementation Architecture : concepts to reality 

## Layering Architecture
- Communication split into layers : each layer responsible for part of the communication
- Can change layer without disrupting other layers 
- Protocol Layering concept (not the actual IP Model): Open Systems Interconnection Model (OSI) by ISO International Organization for Standardization (ISO)
- Not all layers of OSI Model are implemented in network devices 

## OSI Model (only conceptual not actually used)
  -- End Hosts -- 
  1. Application : visible to user; most innovation in this layer
  2. Presentation : encryption/decryption; format conversion; standard encodings for information
  3. session : represent ongoing interactions b/w applications protocols provides: connection initiation and restart; check-pointing (saving work)
  4. transport : provides flow of data between sessions (protocols: TCP/UDP)

  -- Networked Devices Below --
  5. network : where packets go (in packet networks like TCP/IP); addressing scheme for hosts and routing algorithms; Protocol: IP 
  6. data link : provide protocol to connect to neighbor (same medium); if more than one neighbor: `multi-access network`; handles `Frames`; Eg protocols : Ethernet, WiFi
  7. physical : phone line, fiber optic cables

##  Multiplexing; Demultiplexing and Encapsulation in Layers Implementations
- `Protocol Multiplexing`: different protocols to coexist on the same infra. Allows multiple connections (instantiations) of the same protocol object to be used without being confused
- `Identifier`: used to determine which protocol or stream of information belongs together
- Protocol Identifier: field in `Link Layer` frames, to indicate which protocol is being used in link layer frame
- `Protocol Data Unit (PDU)`: object, packet or message carried by a layer
- N-1 layer treats Nth layer PDU as opaque (promises to not read content)
- Each layer N-1 prepends header or sometimes trailer to incoming Nth layer PDU
- Demux identifiers: Hardware Addr, IP Addr, Port numbers.
- `MAC Address`: Media Access Control Address; 48bit destination address and 16 bit ethernet type
- Frame's payload: remaining bytes after removal of header and trailer information
- IPv4 protocol field (called header in IPv6): used to check which protocol to invoke next
- An another IP datagram can appear from IP datagram's payload (used in tunneling)

## Port numbers
- 16 bit non-negative intergers.
- used in Network layer (IP PDU)
- common assigned port numbers: 
  - SSH: 22  
  - SMTP: 25
  - HTTP: 80, HTTPS: 443
- each link-layer interface has one IP address

# Internet Address Architecture

## IP Address expression
- dotted-quad: ipv4 : 255.255.255.255 : 32bit : 4bytes
- colon seperated **blocks**: ipv6: hex notation: 5f05:0000:80ad:0058:0058:2023:1d11
- leading zeros can be omitted: 5f05:0000:80ad:58:58:2023:1d11
- all zero blocks can be replaced with double colon: 5f05::80ad:58:58:2023:1d11
- ipv4 mapped ipv6: represent ipv4 in ipv6; ::ffff:10.0.0.1 = 10.0.0.1
- ipv4 compatible ipv6: low order 32bit can be represented in dotted-quad in ipv6; ::1.2.250.1 = ::0102:f001
- seperate ipv6 port number from ip part of url = http://[ffff::ff01]:8080

## Classful Addressing 
- every unicast device had host and network portion
