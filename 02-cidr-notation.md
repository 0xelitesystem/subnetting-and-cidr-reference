# CIDR notation

CIDR notation writes a subnet mask as a slash followed by the number of network bits, so 255.255.255.0 becomes /24 because it has 24 leading 1s. The notation attaches to an address or network, like 192.168.1.0/24, meaning the first 24 bits are the network and the last 8 are for hosts. CIDR stands for Classless Inter-Domain Routing, and the point is that the split can happen at any bit, not only at octet boundaries.

## Reading the prefix

The number after the slash is the prefix length: how many bits from the left are the network. A /24 keeps 24 network bits and leaves 32 minus 24, which is 8, host bits. A /16 keeps 16 and leaves 16. A /8 keeps 8 and leaves 24. Bigger prefix numbers mean more network bits, fewer host bits, and therefore smaller subnets with fewer addresses.

## Hosts per prefix

Host bits determine block size. A block has 2 to the power of the host-bit count total addresses, and the usable host count is that minus 2, because one address is the network and one is the broadcast. So /24 has 8 host bits, 256 total, 254 usable. Here is a small table:

    /24   8 host bits    256 total    254 usable
    /25   7 host bits    128 total    126 usable
    /26   6 host bits     64 total     62 usable
    /27   5 host bits     32 total     30 usable
    /28   4 host bits     16 total     14 usable
    /30   2 host bits      4 total      2 usable

## Off the octet boundary

Classful thinking stopped at /8, /16, and /24. CIDR removes that limit, so a /26 is perfectly normal: 26 network bits, 6 host bits, 64 addresses per block. This lets you carve address space to the size you actually need instead of wasting a full /24 on a link that needs four addresses. The /31 and /32 are special narrow cases used for point-to-point links and single-host routes.
