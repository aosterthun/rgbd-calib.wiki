The RGBDRI allows users to access parts of the rgbd framework from inside C++ and Python applications. To do so, users have to start a RGBDRI server on a computer that is connected to rgbd sensors. On RGBDRI server can handle multiple clients. 

Clients can be registered at the server by sending a `KinectDaemonHandshake`. If this handshake is successful, the server starts a new thread for the client that handles further communication between server and client.
 