every device has a unique IPv4 address on it's network, four numbers separated by periods
subnet masks used by the local device to  determine if something is on the local subnet or is outside of it
default gateway allowes you to communicate outside the network.
loopback address is used to define your local device without knowing a specific IP address. 127.0.0.1. The whole 127.0.0.0/8 range is loopback.
240.0.0.1-254.255.255.254 are reserved for future use or testing
virtual IP addresses are used internally inside a device
any time an IP is used it is osi layer 3
ip address is 4 bytes/octets or 32 bits; each octet is 8 bits, 0–255
IP addresses are assigned through DHCP(Dynamic Host Configuration Protocol) or manually set through a static IP
devices that have no DHCP are still assigned a link-local address that cannot access anything that isn't on the local network, this is done using APIPA and the ranges for it are 169.254.0.0/16.
private IP addresses cannot communicate with the public internet on their own, internet communication from them goes through network address translation
Private ranges
  - 10.0.0.0/8
  - 172.16.0.0/12 (172.16 through 172.31)
  - 192.168.0.0/16