# types of networks
1) Bus Topology :
```
      [node]            [node]
        |                 |
------------------------------
    |            |
  [node]       [node]
```
> [!NOTE]
> Used in CDMA (calling technology)

- cheapest to implement
- relies on one cable for communication (entire network down if damaged)
- mode devices = network congestion

2) Ring Topology
```
    [node]---[node]
  /                 \
[node]            [node]
  |                  |
[node]            [node]
    \               /
    [node]---[node]
```
- congestion
- want to add node = can break network down
- no central device
- each node is connected to adjacent node using one cable

3) Star Topology
```
     [node]   [node]
        \      /
         \    /
[node]----[hub]-----[node]
          /    \
         /      \
      [node]   [node]
```
- easy to add and remove nodes
- resistant to physical damage

4) Mesh 
- cable needed formula : 
```
fraq{n(n - 1), 2}
```
- used in military, telecom

5) Tree
-
