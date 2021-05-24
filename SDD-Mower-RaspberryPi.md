# Raspberry Pi

## WifiClient

This module manages the communication with the server with the usage of a  websocket It has functionalities that takes care of opening the connection, taking care of 
incomming messages, handles errors and shutdowns. 
A class was also created in this file, called WebSocket. This class contains functions that can access the data that is stored in the module and also initialize the socket.  

## DataHandler

This object is a handler that helps to store information about the mower position in the correct place depending on the internet connection. The datahandler initializes the Firestore and MongoDB modules to enable the usage of the storage functionality it is responsible for. When there is no internet connection available in the device, the position data will be stored locally in the raspberry whenever the mower moves in the area. The locally stored data will then be stored in the cloud database when the internet is up and running. The reason for this is not to lose track of previous places the mower has been on while the internet has been cut off. 

## Firestore
The mower's position had to be stored on a cloud database to help the web application retrieve the information and visualize the path of the mower. It is because of this reason we use a cloud database called Firestore. The script located inside this object has functions that will be called from the main script (if there is an internet connection available) to store the new position of the mower in the cloud.

## ProtocolHandler

## MongoDB

## UsbCommunicator

## Main

The main module is the script in the raspberry that makes use of all the different modules mentioned above and binds them together. This module initializes the wifiClient, the DataHandler, the protocolHandler and the UsbCommunicatior. 

The functionality of this module was placed inside an infinite while loop to keep the Raspberry running until it is shut off. In the loop, checks for messages from both the arduino and the app are made. If a message is received, it is sent forward to the right recipient. If a message is received from the app, it is transferred to the arduino. If a message is received from the arduino, it is transfered to the backend, and if that message states that a collision has occured, that specific part is sent to the app. The code is structured in a way so that is is understandable where to write new code if extensions to this projects would be made, such as if the arduino would send messages that are for the Raspberry only. 

None of the above mentioned functionalities can be reached if the cennection has been lost in some way, in that case the raspberry will send a message to the arduino telling it to set the mower in auto driving mode. 


# Code-structure

## Local storage

In order to save the path of the mower even if a disconnect occurs, a local database has been implemented on the Raspberry Pi. MongoDB, a NoSQL database is used. MongoDB stores the data in collections consisting of documents. The reason why we are using a NoSQL database is because we are using Firebase firestore as our main database. Since Firebase is also a NoSQL database, it is much easier when we want to sync the two databases if both databases have the same structure.
The database has been used for storing the mower path data. The data will be stored according to the following structure that is save in a collection called "mowerdata":
```json
{
    "_id": "60ab5f638b58a5772bf7ddae",
    "time": "2021-05-24 10:10:11",
    "path": [
        {
             "x": 500,
             "y": 12,
             "collision": false,
             "onLine": true
        },
        {
             "x": 35124,
             "y": 132,
             "collision": false,
             "onLine": true
        }
     ]
}
```