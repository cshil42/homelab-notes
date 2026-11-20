Messer OSI model video:
- broad overview of the systems data is going through
- seven layers from application to  physical
- All People Seem To Need Data Processing: Application, Presentation, Session, Transport, Network, Data Link, Physical
- L1 Physical layer is signals, cabling, connectors. issues with physical infra
	Cables, Fiber, and the signal itself
- L2 Data Link layer/ MAC address layer: network switches run on this layer
	Frame, MAC address, Extended unique identifier, Switches
- L3 Network layer/ Routing layer: IP addresses, subnet masks
	IP Address, Router, Packet
- L4 Transport layer/ Post office layer: TCP(Transmission control protocol) and UDP(User Datagram Protocol) divides data into Segments and datagrams to send data in readable chunks
	TCP segment, UDP datagram
- L5 Session layer: Communication between devices, control protocols
	Control protocols, Tunneling protocols
- L6 Presentation layer: character encoding, application encryption/decryption. often combined with the application layer
	Application encryption (SSL/TLS)
- L7 Application layer: layer that the end user interacts with, HTTP FTP DNS POP3
	End user
- L4: segment (TCP) / datagram (UDP)
- L3: packet
- L2: frame
- L1: bits

## Lab: tcpdump capture on virbr0 (2026-11-20)

| Protocol | Port | TCP/UDP | OSI layer | What I saw in tcpdump |
|----------|------|---------|-----------|-----------------------|
| ICMP     |none  |neither  |three      |I saw a echo request/reply over IP, no flags or ports, just a communication between two devices.                       |
| DNS      |53    |UDP      |seven       |I saw the source ask the destination what the ipv4 address of it was and get back a response with the answer and an ID to match the two|
| HTTP     |80    |TCP      |seven       |I saw a handshake between the client and web server|
| HTTPS    |443   |TCP      |seven(TLS at 6)|I saw a handshake between client and web server and then a second handshake over that connection that negotiated encryption|
| SSH      |22    |TCP      |seven      |I saw a continuous connection between two devices that continued after the initial handshake|

TCP handshake flags:
- [S] SYN
- [S.] SYN-ACK
- [.] ACK
- [P.] actual request
- [F.] close connection