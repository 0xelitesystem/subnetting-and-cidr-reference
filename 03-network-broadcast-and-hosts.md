# Network, broadcast, and hosts

Inside every subnet, two addresses are reserved and the rest are usable hosts. The network address is the first address in the block, the one where all host bits are 0, and it names the subnet itself. The broadcast address is the last address, the one where all host bits are 1, and a packet sent to it goes to every host on the subnet. Everything between them is assignable to real devices.

## The network address

The network address is what you get by setting every host bit to 0. It is the identity of the subnet, used in routing tables and in CIDR notation. You never assign it to a device. For a /24 like 192.168.1.0/24, the network address is 192.168.1.0, the first address in the block, because the host octet is all zeros.

## The broadcast address

The broadcast address sets every host bit to 1, making it the last address in the block. A frame sent to it is delivered to all hosts on that subnet at once. It too is never assigned to a single device. For 192.168.1.0/24 the broadcast is 192.168.1.255, the host octet all ones.

## The usable host range

The usable hosts are every address strictly between the network and the broadcast. That is why usable count is total minus 2. For a /24 the total is 256, so usable is 254, running from 192.168.1.1 to 192.168.1.254. To find any block's range from a prefix: the network is the block's first address, the broadcast is network plus block size minus 1, and the hosts are the addresses in between. Block size is 2 to the power of the host bits, so a /26 has block size 64 and its blocks start at .0, .64, .128, and .192.
