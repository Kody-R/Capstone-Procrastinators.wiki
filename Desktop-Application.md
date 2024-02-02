# Overview
This desktop application will be able to connect to your web browser and mobile device to block specified websites and application.
To start the desktop application:
1. Navigate to the root folder via CLI.
2. Enter `npm run start`

## WebSocket Server
An http server is created with `const server = http.createServer();`. Then a WebSocket server is created with `const wss = new WebSocket.Server({ server });`. 
This allows the desktop application to connect to the web extension and relay the websites to be blocked. 

To send the websites to block we use `const webSites = 'https://www.youtube.com/, https://www.facebook.com/';
        ws.send(webSites);`
