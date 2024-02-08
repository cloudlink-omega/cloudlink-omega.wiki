# DISCOVER
(Dynamic Interconnect for Secure Connections Over Varying Electronic Routes).

DISCOVER is a sub-protocol of the CL5 spec, which intends to optimize performance by dynamically re-assigning hosts and peer connections.

# How it works
1. The server establishes an initial host for a lobby.
2. When a peer connects, they will always connect to the host.
3. Depending upon the approximated distance between peer IP addresses, connections will dynamically pair closer peers together to return to the host.
4. If a peer has too many node peers, some nodes will re-configure their connections based on optimal IP address distances.
5. If the host disconnects, peers will be re-connected together by the server depending on optimal IP address distances, and a new host will be declared in the middle.