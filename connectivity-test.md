# Docker Socket Connectivity & Port Analysis

## tests

### test via nc
On the server container with ip 10.0.0.1, open a listening socket on port 9000.

```bash
nc -lnvp 9000
```
Output:

    listening on [any] 9000 ...

Initiate Connection (Container B) Execute the following on the client container.
Bash

nc 10.0.0.1 9000

Result: The listener on Container A will display the successful handshake:

    connect to [10.0.0.1] from (UNKNOWN) [10.0.0.2] 41290

Persistent Listener

### test with python3 and curl

Server
```bash
python3 -m http.server 9000
```

Client
```bash
curl 10.0.0.1:9000
```

## Remarks

When inspecting network traffic, you may observe ports other than 9000.

## Tips

Always verify the actual listening state within the container to distinguish between mapping artifacts and actual binding errors.
This can be done with the socket statistics, and dump the information.
To see all listening tcp and udp ports do
`ss -lut`
