# iChat: Real-Time Chat App

A small group chat that runs in the browser. Messages reach everyone in the chat straight away, and the chat shows when someone joins or leaves.

![A chat between two people](screenshot.jpg)

## Built with

- [Node.js](https://nodejs.org/) and [Socket.IO](https://socket.io/) for the server
- HTML, CSS and JavaScript for the page

## Run it locally

You need Node.js.

1. Install the packages and start the server:

   ```bash
   cd nodeServer
   npm install
   npm start
   ```

2. Open `index.html` in two browser tabs and enter a different name in each one.
3. Send a message in one tab. It appears in the other tab with a sound.

The server listens on port 8000. If you change the port, change it in `nodeServer/index.js`, `index.html` and `js/client.js`.

## How it works

The page tells the server when you join and when you send a message. The server passes each event on to everyone else who is connected. Messages are not stored, so a new person sees only what is sent after they join.
