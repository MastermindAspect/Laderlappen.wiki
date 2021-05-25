# Firebase 

The database that we have used for the cloud storage is a Firebase firestore.
Firestore is a NoSQL database which stores its data in collections consisting of documents. 
The firestore has been integrated with the Raspberry Pi and web application to be able to share data live between them. The firestore has been used for storing the data that is used for the visualization of the mower path in the web application. The data is sent from the Raspberry Pi to the firestore and then it is retrieved by the web application.

The data stored we store in Firestore follows a specific format. This format can be visualized as follows:

```
image to firebase here
```

The format above is quite similar to the format used in the MongoDB database that is used to store the data temporarily until an internet connection is re-established. The main difference is that, in Firestore, a document can contain collections. As such, in Firestore, the "path" variable is a collection instead of an array (in comparison to the MongoDB database). In Firestore, the "path" collection contains the coordinates of the mower, and a value that tells if the mower has collided ("collision") and a value that tells if the mower is currently on the line ("onLine"). The documents inside the "path" collection are ordered so that the first element is the "oldest" position, and the last element represent the most recent position recorded by the mower.