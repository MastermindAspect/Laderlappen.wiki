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
The app uses the Web Socket protocol. A custom class has been created in the app that uses a Web Socket libray (the Java websocket API). This class (called WifiClient) was created to make it easier to connect to and send data to the Raspberry Pi. The WifiClient class contains the logic for the protocol that is used to send and receieve data between the app and the Raspberry.

The WifiClient utilizes _events_ to make it easy to know when events such as connect, disconnect, and received messages occur.

## MainActivity
MainActivity is the activity which starts when the application first is launched. This activity offers the user a way to connect to the Web socket server. When the connection to the web socket server is successful the application prompts that it is still waiting for the Raspberry (which serves as a middleman between the Arduino and the web socket server) to also connect to the web socket server. When the application is connected to the web socket server and the Raspberry also is connected the user will be redirected to the "controller" view.
## AutomowerControllerActivity
AutomowerControllerActivity gets initiated from MainActivity when the right conditions has been met. The AutomowerActivity offers the user a way to give the mower realtime commands (the commands that can be sent is shown under the "commands" section). When a user tries to send a command to the mower the activity checks if the Raspberry still is connected to the web socket server and if internet connection still is available, this is shown in the code below.

This code shows how the activity checks whether we have internet connection or not.
```
fun isOnline(context: Context): Boolean {
    val connectivityManager = context.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
    if (connectivityManager != null) {
        val capabilities = connectivityManager.getNetworkCapabilities(connectivityManager.activeNetwork)
        if (capabilities != null) {
            if (capabilities.hasTransport(NetworkCapabilities.TRANSPORT_CELLULAR)) {
                Log.i("Internet", "NetworkCapabilities.TRANSPORT_CELLULAR")
                return true
            } else if (capabilities.hasTransport(NetworkCapabilities.TRANSPORT_WIFI)) {
                Log.i("Internet", "NetworkCapabilities.TRANSPORT_WIFI")
                return true
            } else if (capabilities.hasTransport(NetworkCapabilities.TRANSPORT_ETHERNET)) {
                Log.i("Internet", "NetworkCapabilities.TRANSPORT_ETHERNET")
                return true
            }
        }
    }
    return false
}
``` 
This code shows how the activity registers listeners which gets fired when the Raspberry connects or disconnects to the web socket server.
```
socket.onDisconnectRaspberry.add { canSendMessage = false }
socket.onConnectRaspberry.add { canSendMessage = true }
```





