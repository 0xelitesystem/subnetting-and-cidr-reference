# Worked example: 192.168.1.0/24

Take the block 192.168.1.0/24 and compute everything by hand. The prefix is /24, so 24 network bits and 8 host bits. Block size is 2 to the power of 8, which is 256. The network address is 192.168.1.0, the broadcast is 192.168.1.255, and the usable hosts run from 192.168.1.1 to 192.168.1.254, which is 254 addresses.

## Finding the three numbers

Mask for /24 is 255.255.255.0. The host part is the last octet. Set the host octet to 0 for the network: 192.168.1.0. Set it to 255 for the broadcast: 192.168.1.255. The first usable host is network plus 1, 192.168.1.1. The last usable host is broadcast minus 1, 192.168.1.254. Total addresses 256, usable 254. Every one of those numbers came from the host-bit count alone.

## Splitting the /24 into two /25 blocks

Move the prefix from /24 to /25. Now 25 network bits, 7 host bits, block size 2 to the power of 7, which is 128. The /24 splits into two /25 blocks that start at .0 and .128.

    First  half  192.168.1.0/25    network .0    broadcast .127   hosts .1 to .126    (126 usable)
    Second half  192.168.1.128/25  network .128  broadcast .255   hosts .129 to .254  (126 usable)

## Checking the math

The two halves must exactly tile the original with no gap and no overlap. First half covers .0 through .127, second covers .128 through .255, together .0 through .255, which is the whole /24. Usable hosts: 126 plus 126 is 252, two fewer than the original 254, because splitting created a second network address and a second broadcast address (the new .128 network and the new .127 broadcast). That two-address cost per extra subnet is the price of subdividing, and the tiling checks out.
