# Messages Overview

## Structure
**ALL** messages between Server and Clients follow this structure:
```json
{
    "type": /* ... */,
    "payload": /* ... */
}
```

## Input (Clients --> Server)
These are the keys that server expects to receive, and the additional information that needs to be provided with it.

| Message type (`"type"`) | Description | Fields |
|:--------------|:-------------|:--------|
| `JOIN` | Mobile Client wants to join the game | `payload: String` (username) |
| `MOVE` | Mobile Client sends direction of movement | `payload: String` ("LEFT" \| "RIGHT") |
| `JUMP` | Mobile Client sends action of jumping | `payload: null` |
| `SPECTATE` | Flutter Client joins game as spectator  | `payload: null` |

## Output (Server --> Clients)
These are the keys that server will send to clients when needed.

| Message type (`"type"`) | Description | Fields |
|:--------------|:-------------|:--------|
| `PLAYERS` | Server sends information of current players | `payload: JSON` |
| `GAMESTATE` | Server sends information of current game, including players and match | `payload: JSON` |
| `GAME START` | Server informs that game goes from waiting room to play | `payload: null` |
| `ACCEPTED JOIN` | Server confirms Mobile Clients of accepted join requests | `payload: null` |
| `REFUSED JOIN` | Server negates Mobile Clients joining the game | `payload: null` |
| `ACCEPTED SPECTATE` | Server confirms Flutter Clients of accepted spectate requests  | `payload: null` |
| `REFUSED SPECTATE` | Server negates Flutter Clients spectating the game | `payload: null` |

# Messages examples by type

## Input (Clients --> Server)
### JOIN
```json
{
    "type": "JOIN",
    "payload": "Joe"
}
### MOVE
```json
{
    "type": "PLAYERS",
    "payload": "RIGHT"
}
### JUMP
```json
{
    "type": "PLAYERS",
    "payload": ""
}

## Output (Server --> Clients)
### PLAYERS
```json
{
    "type": "PLAYERS",
    "payload": {
        /* WIP */
    }
}
### GAMESTATE
```json
{
    "type": "PLAYERS",
    "payload": {
        /* WIP */
    }
}