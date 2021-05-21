# Firebase 

The database that we have used for the cloud storage is a Firebase firestore.
Firestore is a NoSQL database which stores its data in collections consisting of documents. 
The firestore has been integrated with the Raspberry Pi and web application to be able to share data live between them. The firestore has been used for storing the data that is used for the visualization of the mower path in the web application. The data is sent from the Raspberry Pi to the firestore and then it is retrieved by the web application.