Data Tunnelling is the main portion of the jProxy protocol. Data Tunnelling is where all the TCP, UDP and ICMP packets get sent and forwarded.

This entire section is encrypted, and as such there is an overhead for every packet sent here. All packets sent in the data tunnelling portion will be contained within the payload of this packet.

# Overhead Encrypted Packet
| Direction        | Size (bytes)  | Description  |
| ---------------- |:--------------| ------------ |
| Bidirectional    | 1             | This indicates the payload length divided by 16 (AES requires this) |
| Bidirectional    | **n** * 16    | The payload, encrypted with AES |

