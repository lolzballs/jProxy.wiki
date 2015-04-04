# Initialization Sequence

The initialization sequence is a series of steps which authenticates and sets up a secure connection
between the client and the server.

The stages of the initialization sequence are:
* [Handshake](#Handshake)
* [Login](#Login)
* [Encryption exchange](#Encryption Exchange)

After the initalization sequence, the client and server are free to start Data Tunnelling.

## Handshake
The handshake stage is a crucial part of the jProxy protocol.
This lets the server know what version the client is connecting with and further details.

## Login
The login stage authenticates the user, to prevent malicious connections.
This step is required to allow only authorized people from accessing the server.

## Encryption Exchange
This stage is a crucial part of the security of the system.
In this stage, the client and server exchange RSA keys and the AES key, 
which are used to provide a secure connection for data tunnelling.