Code structure of project
src/motion_driver/src/motion_driver_node.cpp
* controls wheels drivers
* uses i2c interface
* get commands from teleop

src/teleop/src/teleop_node.cpp
* compute velocity according to joystick commands
* send topic with velocity to driver node
* get commands from joystick 

src/joystick_server/src/joystick_server_node.cpp
* works as server, receives requests for external machine
* publish received bytes to topic teleop

src/camera_streamer/src/camera_streamer_node.cpp
* send data from camera to client via udp