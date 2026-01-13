
### TAP Devices
TAP devices are virtual network interfaces. They let us inject network traffic from host/containers into ns-3.

### AODV Routing
AODV (Ad-hoc On-demand Distance Vector) is a routing protocol for mobile networks. When a node needs to reach another node:
1. It broadcasts a "Route Request" (RREQ)
2. Other nodes forward this until it reaches the destination
3. The destination sends back a "Route Reply" (RREP)
4. Now packets can flow!

This is different from your home network where a router knows all paths. In AODV, nodes discover routes on-the-fly.

### Mobility Models
Nodes can move! Choose a mobility model:

| Model | Behavior |
|-------|----------|
| `static` | Nodes stay in place |
| `random-waypoint` | Nodes pick a random destination, move there, pause, repeat |
| `random-walk` | Nodes wander around continuously |