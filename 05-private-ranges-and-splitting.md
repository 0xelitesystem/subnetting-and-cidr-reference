# Private ranges and splitting

RFC 1918 sets aside three IPv4 ranges for private use, meaning they are for internal networks and are never routed on the public internet. They are 10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16. Home and office networks use these behind network address translation, which is why 192.168.x.x and 10.x.x.x look so familiar. Splitting a block means raising the prefix to carve one network into several smaller ones.

## The three private ranges

The 10.0.0.0/8 range gives about 16.7 million addresses, the largest private block, common in big internal networks. The 172.16.0.0/12 range spans 172.16.0.0 to 172.31.255.255, about a million addresses, often used in mid-size deployments. The 192.168.0.0/16 range, 65,536 addresses, is the home and small-office default, usually sliced into /24 subnets like 192.168.1.0/24. Traffic to these addresses stays local; a router will not forward it to the public internet.

## How splitting works

To split a block, borrow bits from the host part and give them to the network part, which raises the prefix. Borrow 1 bit and one block becomes two; borrow 2 bits and it becomes four; borrow n bits and it becomes 2 to the power of n subnets, each one smaller. A /24 borrowing 2 bits becomes four /26 blocks. The new blocks start at multiples of the new block size.

## A splitting example

Split 192.168.1.0/24 into four equal subnets. Borrow 2 bits, so the new prefix is /26 and the new block size is 64. The four subnets are:

    192.168.1.0/26     hosts .1 to .62      broadcast .63
    192.168.1.64/26    hosts .65 to .126    broadcast .127
    192.168.1.128/26   hosts .129 to .190   broadcast .191
    192.168.1.192/26   hosts .193 to .254   broadcast .255

Each holds 62 usable hosts, the four together cover .0 to .255 with no overlap, and each loses its own network and broadcast address, which is the ordinary cost of subdividing. Verify by checking that the blocks tile the parent exactly, as they do here.
