### Overview:
This lab was designed to create a better understanding of subnetting and static routing. This involved subnetting a network into four different LANs being connected by two routers.

### Tips:
Always double check what the subnetting address needs to end with.

for ip route command [target network address] [subnet mask] [the ip address of the next router]

### Troubleshooting:
I was running into the problem of my networks overlapping or being invalid so I solved this by wasting a bunch of space between the EAST-WEST network and the SalesWest network. Once all of the network addresses were ending with 0s there were no more problems.