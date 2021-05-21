# Introduction
The mobile application works as a manual controller for the mower. It connects to the middleman web socket server in order to communicate and send commands that the mower executes. The application offers a well designed UI which lets the user make touch-inputs which then gets translated into protocol-code and then gets sent to the web server.  

# Components

## Commands
The available commands that the app can send are as follows;
* Movement commands (forward, backwards, left & right).
* Auto-drive toggle (on/off).

# Code-structure

## UI
The UI is designed with help from a third-party website called "Figma" which offers an easy way to build up a [UI](https://www.figma.com/file/PPnW3Rwa2v5RL2zYJTq1is/automower?node-id=6%3A10) .
## Wifi-client
# William & Albert

## MainActivity
MainActivity is the activity which starts when the application first is launched. This activity offers the user a way to connect to the Web socket server. When the connection to the web socket server is successful the application prompts that it is still waiting for the Raspberry (which serves as a middleman between the Arduino and the web socket server) to also connect to the web socket server. 
## AutomowerControllerActivity





