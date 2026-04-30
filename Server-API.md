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

## Output (Server --> Clients)
These are the keys that server will send to clients when needed.

| `"type"` | Description | `"payload"` |
|:--------------|:-------------|:--------|
| `PLAYERS` | Server sends information of current players | `Object[]` |
| `GAME STATE` | Server sends information of current game, including players and match | `Object` |
| `START GAME` | Server informs that game goes from waiting room to play | `null` |
| `WAIT GAME` | Server informs that game goes from play to waiting room | `string` (reason) |
| `ACCEPTED JOIN` | Server confirms Mobile Clients of accepted join requests | `null` |
| `REFUSED JOIN` | Server negates Mobile Clients joining the game | `string` (reason) |
| `INVALID MESSAGE` | Server sends info of why message is invalid | `string` (reason) |
| `LEVEL CHANGED` | Server informs that level has changed | `string` (level name) |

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
    "type": "MOVE",
    "payload": "RIGHT"
}
```
### JUMP
```json
{
    "type": "JUMP",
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
            "name": "Joe"
        },
        /* ... */
    ]
}
```
### GAME STATE
```json
{
  "type": "GAME STATE",
  "payload": {
    "players": [
      {
        "name": "RIGHT",
        "x": 587,
        "y": 337,
        "isMovingLeft": true,
        "isMovingRight": false,
        "isJumping": false,
        "hasKey": false,
        "hasCompletedLevel": true
      }
    ],
    "currentLevel": {
      "name": "first_level",
      "isDoorOpen": true,
      "isKeyTaken": true,
      "isLeverActivated": true
    }
  }
}
```