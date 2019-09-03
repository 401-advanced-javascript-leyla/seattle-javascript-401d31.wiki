* ## What is WebSocket?
  WebSocket is a computer communications protocol, providing full-duplex communication channels 
  over a single TCP connection. 

* Why WebSocket?
    The WebSocket protocol enables interaction between a web browser (or other client 
  application) and a web server with lower overhead than half-duplex alternatives such as HTTP 
  polling, facilitating real-time data transfer from and to the server. This is made possible by 
  providing a standardized way for the server to send content to the client without being first 
  requested by the client, and allowing messages to be passed back and forth while keeping the 
  connection open.
     Socket.IO enables real-time bidirectional event-based communication. It works on every 
  platform, browser or device, focusing equally on reliability and speed. Socket.IO is built 
  on top of the WebSockets API (Client side) and Node.js. It is one of the most depended upon 
  library on npm (Node Package Manager).

* Socket.IO is a **JavaScript library** for real-time web applications. It enables real-time, 
  bi-directional communication between web clients and servers. It has two parts: a client- 
 side library that runs in the browser, and a server-side library for node.js. Both components 
 have an identical API.

* Real-time applications
  A real-time application (RTA) is an application that functions within a period that the user 
  senses as immediate or current. (Like instant messengers, push notifications)

* Socket.IO allows you to “namespace” your sockets, which essentially means assigning 
  different endpoints or paths. (The default namespace is the root '/')This is a useful feature to minimize the number of resources 
  (TCP connections) and at the same time separate concerns within your application by 
  introducing separation between communication channels. Multiple namespaces actually share 
  the same WebSockets connection thus saving us socket ports on the server.

  Namespaces are created on the server side. However, they are joined by clients by sending a 
  request to the server.

* We can create our own custom namespaces. To set up a custom namespace, we can call the ‘of’ function on the server side
`var app = require('express')();`
`var http = require('http').Server(app);`
`var io = require('socket.io')(http);`

`app.get('/', function(req, res) {`
   `res.sendfile('index.html');`
`});`

`var nsp = io.of('/my-namespace');`
`nsp.on('connection', function(socket) {`
   `console.log('someone connected');`
   `nsp.emit('hi', 'Hello everyone!');`
`});`

`http.listen(3000, function() {`
   `console.log('listening on localhost:3000');`
`});`

Now, to connect a client to this namespace, you need to provide the namespace as an argument to the io constructor call to create a connection and a socket object on client side.

For example, to connect to the above namespace, use the following HTML −
`<!DOCTYPE html>`
`<html>`
   `<head>`
      `<title>Hello world</title>`
   `</head>`
   `<script src = "/socket.io/socket.io.js"></script>`
   
   `<script>`
      `var socket = io('/my-namespace');`
      `socket.on('hi',function(data) {`
         `document.body.innerHTML = '';`
         `document.write(data);`
      `});`
   `</script>`
   `<body></body>`
`</html>`

* Rooms
  Within each namespace, you can also define arbitrary channels that sockets can join and 
  leave. These channels are called rooms. Rooms are used to further-separate concerns. Rooms 
  also share the same socket connection like namespaces. One thing to keep in mind while using 
  rooms is that they can only be joined on the server side.

* Debug
  Server-side: 
`DEBUG=* node app.js`
  Client-side: (put this to console)
`localStorage.debug = '*';`



