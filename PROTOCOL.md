# LibreTube Remote Control Protocol

This document outlines the WebSocket communication protocol for remotely controlling the LibreTube app.

## Connection

The app will connect to the WebSocket server using the URL, username, and password configured in the app's settings.

## Message Format

All messages exchanged between the app and the server will be in JSON format. Each message will have a `command` field that specifies the action to be performed, and an optional `payload` field that contains any additional data required for the command.

```json
{
  "command": "command_name",
  "payload": {
    "key": "value"
  }
}
```

## Commands

The following commands can be sent from the server to the app:

### Play

Starts playing the current video.

```json
{
  "command": "play"
}
```

### Pause

Pauses the current video.

```json
{
  "command": "pause"
}
```

### Seek

Seeks to a specific timestamp in the current video.

```json
{
  "command": "seek",
  "payload": {
    "timestamp": 120
  }
}
```

### Set Volume

Sets the volume of the player.

```json
{
  "command": "set_volume",
  "payload": {
    "volume": 0.8
  }
}
```

### Set Video

Loads and plays a new video.

```json
{
  "command": "set_video",
  "payload": {
    "video_id": "video_id"
  }
}
```

### Next Video

Plays the next video in the queue.

```json
{
  "command": "next_video"
}
```

### Previous Video

Plays the previous video in the queue.

```json
{
  "command": "previous_video"
}
```
