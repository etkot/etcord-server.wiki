On this page you can learn how the Etcord specification works so that you can make your own Etcord server, client or bot

Etcord uses two sockets: TCP and UDP (default on port 3879)

# Packets
Communication happens with packets. Packets are constructed like this

| Field Name | Field Type     | Notes                                                                 |
|------------|----------------|-----------------------------------------------------------------------|
| Length     | ushort         | Length of Packet ID + Data                                            |
| Packet ID  | char           | One of the packet IDs listed below                                    |
| Data       | Byte Array     | Depends on the connection state and packet ID, see the sections below |



## Field Types

| Field Type     | Size (bytes)          | Notes                                                      |
|----------------|-----------------------|------------------------------------------------------------|
| char           | 1                     | Integer between -128 and 127                               |
| uchar          | 1                     | Integer between 0 and 255                                  |
| short          | 2                     | Integer between -32768 and 32767                           |
| ushort         | 2                     | Integer between 0 and 65535                                |
| int            | 4                     | Integer between -2147483648 and 2147483647                 |
| bool           | 1                     | Boolean value. False is `0x00` and everything else is true |
| string         | n                     | NULL terminated string                                     |
| data           | n                     | Arbitary data. Type and length is known form context       |
| optional X     | 0 or size of X        | Whether set or not is known from context                   |
| array of X     | count times size of X | Count is known from context                                |
| X enum         | size of X             | Meanings are listed in notes                               |

[Structures are listed after packets](#structures)



## TCP Packets
Packets sent on the TCP socket



### HANDSHAKE

This is the first packet a client sends to a server. If some other packet is sent the connection will be closed. If this packet isn't sent in the first 30 seconds the connection will also be closed.
| Packet ID | Sent To  | Field Name             | Field Type     | Notes                                                                |
|-----------|----------|------------------------|----------------|----------------------------------------------------------------------|
| 0x00      | Server   | Protocol Version Major | uchar          | Major version of the protocol to use                                 |
|           |          | Protocol Version Minor | uchar          | Minor version of the protocol to use                                 |
|           |          | Next state             | uchar enum     | (None = 0, Login = 1)                                                |

| Packet ID | Sent To  | Field Name             | Field Type     | Notes                                                                |
|-----------|----------|------------------------|----------------|----------------------------------------------------------------------|
| 0x00      | Client   | Next state             | uchar enum     | (None = 0, Login = 1)                                                |

if Next State is None the connection will now be closed



#### Errors

| Error Code | Error Data | Meaning                   | Notes                  |
|------------|------------|---------------------------|------------------------|
| 0x01       | 2 x uchar  | Protocol version too low  | Data will have the major and minor version of the lowest protocol version that the server accepts |
| 0x02       | 2 x uchar  | Protocol version too high | Data will have the major and minor version of the highest protocol version that the server accepts |

After sending the error message the server closes the connection


### ERROR

General error sent when a client sends a malformed request
| Packet ID | Sent To  | Field Name          | Field Type     | Notes                                                                |
|-----------|----------|---------------------|----------------|----------------------------------------------------------------------|
| 0x01      | Client   | Packet ID           | uchar          | The packet ID of the request that caused this error (`0` if general) |
|           |          | Error Code          | uchar          | See the lists in messages. For general errors see the list below.    |
|           |          | Error Data Lenght   | ushort         | Length of Error Data                                                 |
|           |          | Error Data          | data           | Data related to the Error Code. Can be empty.                        |



### LOGIN

Should be done after handshake
| Packet ID | Sent To  | Field Name          | Field Type          | Notes                                       |
|-----------|----------|---------------------|---------------------|---------------------------------------------|
| 0x02      | Server   | Name                | string              | Username the client wants to use            |

| Packet ID | Sent To  | Field Name          | Field Type          | Notes                                       |
|-----------|----------|---------------------|---------------------|---------------------------------------------|
| 0x02      | Client   | Client ID           | ushort              | Client's ID set by server                   |



### CLIENT CONNECTED

Sent when a new client connected to the server
| Packet ID | Sent To  | Field Name          | Field Type          | Notes                                       |
|-----------|----------|---------------------|---------------------|---------------------------------------------|
| 0x03      | Client   | Client ID           | ushort              | ID of the new client                        |
|           |          | Name                | string              | Username of the new client                  |

The client that just connected can ignore this packet



### CLIENT DISCONNECTED

Sent when a client disconnects
| Packet ID | Sent To  | Field Name          | Field Type          | Notes                                       |
|-----------|----------|---------------------|---------------------|---------------------------------------------|
| 0x04      | Client   | Client ID           | short               | ID of the client that disconnected          |

If the client was in a voice channel when disconnecting a [VOICE CHANNEL LEAVE](#voice-channel-leave) packet will also be sent



### GET CLIENTS

Client asks server for other clients that are connected
| Packet ID | Sent To  | Field Name          | Field Type               | Notes                                      |
|-----------|----------|---------------------|--------------------------|--------------------------------------------|
| 0x05      | Server   | Type                | uchar enum               | (Get all = 0, Get one = 1, Get many = 2)   |
|           |          | Client ID           | optional ushort          | Set if Type is 1                           |
|           |          | Count               | optional ushort          | Set if Type is 2                           |
|           |          | Client IDs          | optional array of ushort | Set if Type is 2                           |

| Packet ID | Sent To  | Field Name          | Field Type          | Notes                                          |
|-----------|----------|---------------------|---------------------|------------------------------------------------|
| 0x05      | Client   | Count               | ushort              | Number of elements in the client array         |
|           |          | Clients             | array of [ClientData](#clientdata) |                                 |



### GET CHANNELS

| Packet ID | Sent To  | Field Name          | Field Type          | Notes                                          |
|-----------|----------|---------------------|---------------------|------------------------------------------------|
| 0x06      | Server   |                     |                     |                                                |

| Packet ID | Sent To  | Field Name          | Field Type          | Notes                                          |
|-----------|----------|---------------------|---------------------|------------------------------------------------|
| 0x06      | Client   | Count               | ushort              | Number of elements in the channels array       |
|           |          | Channels            | array of [ChannelData](#channeldata) |                               |



### GET CHAT HISTORY

| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                   |
|-----------|----------|---------------------|------------|---------------------------------------------------------|
| 0x10      | Server   | Channel ID          | ushort     | ID of the channel to get messages from                  |
|           |          | Count               | ushort     | The max amount of messages the client wishes to receive |
|           |          | Offset ID           | ushort     | Get Count messages before message with this ID          |

| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                   |
|-----------|----------|---------------------|------------|---------------------------------------------------------|
| 0x10      | Client   | Channel ID          | ushort     | ID of the channel the messages are from                 |
|           |          | Count               | ushort     | Number of elements in the messages array                |
|           |          | Messages            | array of [MessageData](#messagedata) |                               |

First message in a text channel should be an empty message set by the server (Client ID `0`)
If the given channel doesn't have text chat an empty array is given



### CHAT MESSAGE

Used to send or receive a newly sent chat message message
| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                   |
|-----------|----------|---------------------|------------|---------------------------------------------------------|
| 0x11      | Server   | Channel ID          | ushort     | ID of the channel where to send this message            |
|           |          | content             | string     | Text content of the message                             |

| Packet ID | Sent To  | Field Name          | Field Type                  | Notes                                                   |
|-----------|----------|---------------------|-----------------------------|---------------------------------------------------------|
| 0x11      | Client   | Channel ID          | ushort                      | ID of the channel this message was sent to              |
|           |          | Message             | [MessageData](#messagedata) | Message data                                            |



### VOICE CHANNEL JOIN

| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                   |
|-----------|----------|---------------------|------------|---------------------------------------------------------|
| 0x20      | Server   | Channel ID          | ushort     | ID of the voice channel to join                         |

| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                   |
|-----------|----------|---------------------|------------|---------------------------------------------------------|
| 0x21      | Client   | Channel ID          | ushort     | ID of the voice channel the client joined               |
|           |          | Client ID           | ushort     | ID of the client that joined                            |

Server will send this message also when the client join a channel. If the Client ID is same as the client's ID it means that the client joined the channel. 



### VOICE CHANNEL LEAVE

| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                   |
|-----------|----------|---------------------|------------|---------------------------------------------------------|
| 0x21      | Server   |                     |            |                                                         |

| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                   |
|-----------|----------|---------------------|------------|---------------------------------------------------------|
| 0x21      | Client   | Channel ID          | ushort     | ID of the voice channel the client left                 |
|           |          | Client ID           | ushort     | ID of the client that left                              |
|           |          | Reason              | char enum  | (Left = 0, Moved = 1, Kicked = 2, Banned = 3)           |

If the Client ID is same as the client's ID it means that the client left the channel. 



## Structures

### ClientData

| Field Name          | Field Type | Notes                                                                                   |
|---------------------|------------|-----------------------------------------------------------------------------------------|
| User ID             | ushort     | This ID is used in later communications about this user (ID `0` is reserver for server) |
| Name                | string     | Username of this client                                                                 |



### ChannelData

| Field Name          | Field Type | Notes                                                                                    |
|---------------------|------------|------------------------------------------------------------------------------------------|
| Channel ID          | ushort     | This ID is used in later communications about this channel (ID 0 is reserver for server) |
| Parent ID           | ushort     | ID of the parent channel. `0` if no parent channel has no parent                         |
| Name                | string     |                                                                                          |
| Type                | char enum  | (None = 0, Text chat = 1, Voice chat = 2, Both = 3)                                      |



### MessageData

Channel ID is known from context
| Field Name          | Field Type | Notes                                                      |
|---------------------|------------|------------------------------------------------------------|
| Message ID          | ushort     | ID of this message (Channel specific)                      |
| Sender ID           | ushort     | User ID of the client that sent this message               |
| Sender Name         | string     | Username of the client that sent this message              |
| Content             | string     | Text content of the message                                |

