# Server Side
The server runs at 30FPS and fires the following events.

The server will send the following events:
* Join room response (statusCode) + Initial state (newPlayerInfo, numRows, numCols, cells, existingPlayersInfo, blocks, collapse time)
* Player joined (playerId, name, colour)
* Player left (playerId)
* Player died (playerId)
* Block spawned (playerId, layoutId, blockId)
* Block position (blockId, x, y, rotation)
* Block placed (blockId)
* Chat (playerId, message)
* Grid column added (leftColumnId)
* Grid column removed (columnId)
* Player score update alarm
* Cell score update alarm
* Grid collapse alarm

# Client side
The client runs at 30 FPS but only changes grid state based on events from the server.

The client will send the following events:
* Join room request (roomId, playerName, colour)
* Block position (x, y, rotation)
* Block drop
* Block placement request
* Chat (message)