# Addresses and masks

An IPv4 address is a 32-bit number, usually written as four decimal octets separated by dots, like 192.168.1.10. A subnet mask is a second 32-bit number that marks which bits belong to the network and which belong to the host. Where the mask has a 1, that bit is network; where it has a 0, that bit is host. The mask always starts with a run of 1s followed by a run of 0s.

## The four octets

Each of the four numbers in an address is one octet, eight bits, so it ranges from 0 to 255. The address 192.168.1.10 is really the 32 bits 11000000.10101000.00000001.00001010. Writing it as four decimals is just a readable shorthand for those 32 bits. All subnet math is bit math on this 32-bit value, and the dotted decimals are for human eyes.

## The subnet mask

The mask 255.255.255.0 is 11111111.11111111.11111111.00000000: the first 24 bits are 1, the last 8 are 0. Pairing it with an address says the first 24 bits are the network number and the last 8 identify a host inside that network. Every device on the same subnet shares the same network bits and differs only in the host bits.

## Network part and host part

To find the network address, keep the address bits where the mask is 1 and set the rest to 0. For 192.168.1.10 with mask 255.255.255.0, the network is 192.168.1.0. The host part is what the mask leaves as 0, here the final octet, which is 10. Two addresses are on the same subnet when their network parts match. This single operation, address ANDed with mask, is the foundation everything else builds on.
