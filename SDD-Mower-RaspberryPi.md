# Raspberry Pi

## WifiClient

This module manages the communication with the server with the usage of a  websocket It has functionalities that takes care of opening the connection, taking care of 
incomming messages, handles errors and shutdowns. 
A class was also created in this file, called WebSocket. This class contains functions that can access the data that is stored in the module and also initialize the socket.  

## DataHandler

## Firestore

## ProtocolHandler

## MongoDB

## UsbCommunicator

## Main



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