Data Tunnelling is the main portion of the jProxy protocol. Data Tunnelling is where all the TCP, UDP and ICMP packets get sent and forwarded.

This entire section is encrypted, and as such there is an overhead for every packet sent here. All packets sent in the data tunnelling portion will be contained within the payload of this packet.

# Overhead Encrypted Packet
| Direction        | Size (bytes)  | Description  |
| ---------------- |:--------------| ------------ |
| Bidirectional    | 1             | This indicates the payload length divided by 16 (AES requires this) |
| Bidirectional    | **n** * 16    | The payload, encrypted with AES |

## TCP

To initiate a TCP connection, the client must:

| Direction | Size (bytes)  | Description  |
| --------- |:--------------| ------------ |
| C -> S    | 1    | (Magic value) 0x41 |
| C -> S    | 4    | The IP Address to connect to |
| C -> S    | 2    | The port to connect to       |
| C -> S    | 2    | The client ID to be used for this connection |

The server, upon receiving this request, will attempt to connect. After success or failure, the server will send a TCP connection response to the client:

| Direction | Size (bytes)  | Description  |
| --------- |:--------------| ------------ |
| S -> C    | 1    | (Magic value) 0x41 |
| S -> C    | 1    | The connection status code (1=_OK_, 0=_Other_, -1=_Connection Refused_, -2=_Timed Out_, -3=_Unreachable_) |
| S -> C    | 2    | The client ID to be used for this connection |

If the connection is broken, the server will send a connection death packet to the client:

| Direction | Size (bytes)  | Description  |
| --------- |:--------------| ------------ |
| S -> C    | 1    | (Magic value) 0x42 |
| S -> C    | 2    | The client ID for this connection |