# Subnetting and CIDR

A plain-language reference on IPv4 addressing and subnetting. It covers what an IP address and subnet mask are, CIDR slash notation, the difference between network, broadcast, and host addresses, how to compute the range a subnet covers, the private address ranges, and how to split a subnet into smaller ones. It includes a full worked example on 192.168.1.0/24 and a prefix-to-hosts table.

## The core idea

An IPv4 address is a 32-bit number, and a subnet mask splits it into a network part and a host part; CIDR notation writes the split as a slash and the number of network bits, like /24. Everything about subnetting follows from that split: the network address is the block's first number, the broadcast is its last, and the usable hosts are the numbers in between. Once you can find those three numbers for a given prefix, you can size, split, and plan any network.

## What is inside

- [01-addresses-and-masks.md](01-addresses-and-masks.md) the 32-bit address, the subnet mask, and how they pair.
- [02-cidr-notation.md](02-cidr-notation.md) the slash prefix and what each length means.
- [03-network-broadcast-and-hosts.md](03-network-broadcast-and-hosts.md) the three special roles inside a block.
- [04-worked-example-192-168-1-0-24.md](04-worked-example-192-168-1-0-24.md) a full walk through one subnet.
- [05-private-ranges-and-splitting.md](05-private-ranges-and-splitting.md) RFC 1918 ranges and dividing a block in two.

## The stance

This reference treats subnetting as arithmetic on a 32-bit number, not memorization. Learn to find the network and broadcast addresses from a prefix and the rest follows. The math is exact and checkable, so every example here is worked out fully rather than asserted.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT. Copyright RBL Industries LLC 2026.
