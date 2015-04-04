The initialization sequence is a series of steps which authenticates and sets up a secure connection
between the client and the server.

The stages of the initialization sequence are:
* [Handshake](#handshake)
* [Login](#login)
* [Encryption exchange](#encryption-exchange)

After the initalization sequence, the client and server are free to start Data Tunnelling.

## Handshake
The handshake stage is a crucial part of the jProxy protocol.
This lets the server know what version the client is connecting with and further details.

| Direction | Size (bytes)  | Description  |
| ----------|:--------------| ------|
| C -> S    | 6      | The string "jProxy" encoded with UTF-8 |
| C -> S    | 1      | The major version of jProxy |
| C -> S    | 1      | The minor version of jProxy |
| S -> C    | 6      | The string "jProxy" encoded with UTF-8 |
| S -> C    | 1      | A status code: 0 = _No Error_, 1 _Unsupported Version_ 

## Login
The login stage authenticates the user, to prevent malicious connections.
This step is required to allow only authorized people from accessing the server.

## Encryption Exchange
This stage is a crucial part of the security of the system.
In this stage, the client and server exchange RSA keys and the AES key, 
which are used to provide a secure connection for data tunnelling.