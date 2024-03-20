# Overview
The Web-Extension will receive a message from the desktop application that will then be initialized as the block list for the web extension. Once the block list is received the extension will then redirect from those web sites in the list or will display a message saying the web site has been blocked. 


## content.js
This file contains the functions to block and redirect from the web sites in the block list, with this script being the centralized java script file for the extension it also contains the listener and general connection pieces to get the extension to interact with the desktop application. 

### findString() 
- This function searches the window object for text and if it finds a match between the URL and text from inside the HTML of the web page it will display a "This site is blocked" message instead of the normal web page. 

### findURL() 
- This function will check the URL of the searched webpage and redirect to google.com if the URLs match. 

### findAllURL() 
- This function will also check the URL of the searched webpage but it goes a step further and will check against an exact match of the URLs and if they match will display a "Domain is blocked" message.

### Nested function calls
- The function calls for the web sites in the block list are nested inside of a for loop in order to grab each website sent from the desktop application correctly. Also parses the time from the message in order to set the timer object on the extension side and begin blocking websites and also unblock them when the timer ends. 


## script.js
This script contains the major chunk of the logic of the interactions with the web socket server used to connect the web extension and desktop application. 

### chrome.runtime.onInstalled.addListener() 
- This function will start the connection to the web socket server once the web extension has been installed. 

### socket.onmessage() 
- This function handles the messages sent from the desktop application to the web extension and once a message is received it will then initialize and log the block list into the console and send it back to the desktop application for verification. 

### socket.onclose() 
- This handles the closing of the web socket connection between the desktop application and the web extension and will log that closing or error if the extension fails to connect to the desktop application. 

### setInterval() *Initialize Websocket*
- This is the current way we are keeping the persistent connection between the desktop application and the web extension. By sending a message very 5 seconds this means that the web extension's service worker will never to inactive, which was causing the web extension and the desktop application to lose connection from each other.

### setInterval() *onInstalled*
- This is used for re-establishing connection between the desktop application and the web extension, if a the connection has been lost. It will does this by trying to reconnect every 5 seconds once the connection has been closed. 

## manifest.json
This is the required manifest file for the extension to be able to be downloaded and also lists the permissions required and declaring of the scripts with their general functionalities so that they can run in accordance to what they are supposed to do. 

