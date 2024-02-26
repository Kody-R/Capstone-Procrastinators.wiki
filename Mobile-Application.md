## Mobile Connection - User

As of 2/26/2024, the user must manually input the server address and port. Then the user can press the connect button to receive a connection message from the server.

## Mobile Connection - Dev

Packages used: 
- `org.java-websocket:Java-WebSocket:1.5.6`

Activity instantiates `WebSocketClient` on button press with custom functionality. 
Custom implementation of `WebSocketClient.onMessage()` changes the `TextView` called `tvReceivedData` to the received message. It does so within a `runOnUiThread` block since network code must run on a separate thread and Android provides a specific interface for making threads that affect the UI. 