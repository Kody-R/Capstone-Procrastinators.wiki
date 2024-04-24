# Button Documentation:

## HTML

Implementing buttons for the desktop application requires 4 different files to operate. To start add a button to the body of the html with:
`    <button id="toMobileSelect" class="continue">Continue</button>
`

The `id="toMobileSelect` is used within the render process to find the specific button with the id=`toMobileSelect`. Once this has been set up, create a render process javascript file. Example `renderer.js`.

## renderer.js

Inside `renderer.js` you will need to find the button you just created. To do this you will do the following: `const toMobileSelect = document.getElementById('toMobileSelect')
` where the id is the id set in the html file.

Now that we have the correct button we want to be able to respond to when the button is pressed. Add another line to add an event listener to the button: 

`toMobileSelect.addEventListener('click', toMobile)
`

Where `toMobile` is the callback function for when the button is pressed. An example callback function is as follows: 
`const toMobile = async () => {
    await window.versions.toMobile()
}`

For this button there are no parameters being passed into the function. The line `await window.versions.toMobile()` will be setup in the next file `preload.js`

## preload.js

`preload.js` is used for communication between the render and main processes in electron. We can invoke the event with the following lines: 

`const { contextBridge, ipcRenderer } = require('electron')
contextBridge.exposeInMainWorld('versions', {
   toMobile: () => ipcRenderer.invoke('to=mobile')
})
`

What it does is when `await window.versions.toMobile()` is called from the renderer process, it sends an event which is being listened to from `main.js`

## main.js

Finally inside the `main.js` file which is the main process you can respond to the event with the following: 

First:

`app.whenReady().then(() => {
    ipcMain.handle('toMobile', toMobile)
})`

Last:

`function toMobile(){
    mainWindow.loadFile('toLoad.html')
}`

Once all of this is set up you will have intercommunication between the main and render processes of the electron application using a button. You can change what data is being sent by adding different parameters into your callbacks etc...

## FileDialog
The file dialog for choosing executable files to block is based on a modified version of the "node-file-dialog" package. (Found [here](https://github.com/LiterallyANoodle/node-file-dialog)) It is called via button press at the session creation screen.

Once open, the windows file dialog is launched with the option to filter by files ending with .exe or All Files. The user can select any executables they wish to block and add them to the list here. Once selected, the names are added to the string that is sent to the Java ApplicationKiller.