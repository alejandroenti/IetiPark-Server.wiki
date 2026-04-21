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

| `"type"` | Description | `"payload"` |
|:--------------|:-------------|:--------|
| `JOIN` | Mobile Client wants to join the game | `String` (username) |
| `MOVE` | Mobile Client sends direction of movement | `String` (`"LEFT"` \| `"RIGHT"` \| `"NONE"`) |
| `JUMP` | Mobile Client sends action of jumping | `null` |
| `SPECTATE` | Flutter Client joins game as spectator  | `null` |

## Output (Server --> Clients)
These are the keys that server will send to clients when needed.

| `"type"` | Description | `"payload"` |
|:--------------|:-------------|:--------|
| `PLAYERS` | Server sends information of current players | `Object[]` |
| `GAME STATE` | Server sends information of current game, including players and match | `Object[]` |
| `START GAME` | Server informs that game goes from waiting room to play | `null` |
| `WAIT GAME` | Server informs that game goes from play to waiting room | `string` (reason) |
| `ACCEPTED JOIN` | Server confirms Mobile Clients of accepted join requests | `null` |
| `REFUSED JOIN` | Server negates Mobile Clients joining the game | `string` (reason) |
| `ACCEPTED SPECTATE` | Server confirms Flutter Clients of accepted spectate requests  | `null` |
| `REFUSED SPECTATE` | Server negates Flutter Clients spectating the game | `string` (reason) |
| `INVALID MESSAGE` | Server sends info of why message is invalid | `string` (reason) |

# Messages examples by type

## Input (Clients --> Server)
### JOIN
```json
{
    "type": "JOIN",
    "payload": "Joe"
}
```
### MOVE
```json
{
    "type": "PLAYERS",
    "payload": "RIGHT"
}
```
### JUMP
```json
{
    "type": "PLAYERS",
    "payload": null
}
```

## Output (Server --> Clients)
### PLAYERS
```json
{
    "type": "PLAYERS",
    "payload": [
        {
            "id": /* ... */,
            "name": "Joe
        },
        /* ... */
    ]
}
```
### GAMESTATE
```json
{
    "type": "GAME STATE",
    "payload": [
        {
            "player": "Joe",
            "x": 3.33,
            "y": 4.44
        },
        /* ... */
    ]
}
```