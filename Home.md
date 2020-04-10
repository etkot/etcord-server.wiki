# Welcome to the Etcord wiki!
Here you can learn how the server and client communication works

# Specification
Etcord uses two sockets: TCP and UDP (default on port 3879)

## Packets
Communication happens with packets. Packets are constructed like this

| Field Name | Field Type | Notes                                                                 |
|------------|------------|-----------------------------------------------------------------------|
| Length     | short      | Length of Packet ID + Data                                            |
| Packet ID  | char       |                                                                       |
| Data       | Byte Array | Depends on the connection state and packet ID, see the sections below |

### Field Types

| Field Type     | Size (bytes) | Notes                                        |
|----------------|--------------|----------------------------------------------|
| char           | 1            | integer between -128 and 127                 |
| unsigned char  | 1            | integer between 0 and 255                    |
| short          | 2            | integer between -32768 and 32767             |
| unsigned short | 2            | integer between 0 and 65535                  |
| int            | 4            | integer between -2147483648 and 2147483647   |
| string         | n            | NULL terminated string                       |

## TCP messages
Messages sent on the TCP socket

### ERROR
Sent when a client sends a malformed request

| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                  |
|-----------|----------|---------------------|------------|--------------------------------------------------------|
| 0x00      | Client   | Error Code          | short      |                                                        |
|           |          | Error message       | string     | 	                                                   |

### GET CLIENTS
Client asks server for clients that are online

| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                  |
|-----------|----------|---------------------|------------|--------------------------------------------------------|
| 0x01      | Server   |                     |            |                                                        |

Server sends a response
| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                  |
|-----------|----------|---------------------|------------|--------------------------------------------------------|
| 0x01      | Client   |                     |            |                                                        |

### GET_CHANNELS
| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                  |
|-----------|----------|---------------------|------------|--------------------------------------------------------|
| 0x02      | Server   |                     |            |                                                        |

### GET_TEXT_HISTORY
| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                  |
|-----------|----------|---------------------|------------|--------------------------------------------------------|
| 0x03      | Server   |                     |            |                                                        |

### CHAT_MESSAGE
| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                  |
|-----------|----------|---------------------|------------|--------------------------------------------------------|
| 0x0A      | Server   |                     |            |                                                        |

### VOICE_CHANNEL_JOIN
| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                  |
|-----------|----------|---------------------|------------|--------------------------------------------------------|
| 0x14      | Server   |                     |            |                                                        |

### VOICE_CHANNEL_LEAVE
| Packet ID | Sent To  | Field Name          | Field Type | Notes                                                  |
|-----------|----------|---------------------|------------|--------------------------------------------------------|
| 0x15      | Server   |                     |            |                                                        |