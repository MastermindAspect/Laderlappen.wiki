# Firebase 

The database that we have used for the cloud storage is a Firebase firestore.
Firestore is a NoSQL database which stores its data in collections consisting of documents. 
The firestore has been integrated with the Raspberry Pi and web application to be able to share data live between them. The firestore has been used for storing the data that is used for the visualization of the mower path in the web application. The data is sent from the Raspberry Pi to the firestore and then it is retrieved by the web application.

The data we store in Firestore follows a specific format. In our Firestore database, the collection containing all mower data is called "mowerData". This database can be visualized as follows:

<img src="https://raw.githubusercontent.com/xjarvik/misc/main/Ska%CC%88rmavbild%202021-05-25%20kl.%2012.59.04.png" width="700"/>

The document ID for each document in the mowerData collection represent the starting time for a "session". In the image above, the document with ID "2021-05-25 12:02:56" contains the path for the session that began at 2021-05-25 12:02:56. 

The "path" collection of the document above looks like this:

<img src="https://raw.githubusercontent.com/xjarvik/misc/main/Ska%CC%88rmavbild%202021-05-25%20kl.%2012.59.30.png" width="700"/>

The format above is quite similar to the format used in the MongoDB database that is used to store the data temporarily until an internet connection is re-established. The main difference is that, in Firestore, a document can contain collections. As such, in Firestore, the "path" variable is a collection instead of an array (in comparison to the MongoDB database). In Firestore, each "path" document contains the coordinates of the mower, and a value that tells if the mower has collided ("collision") and a value that tells if the mower is currently on the line ("onLine"). The documents inside the "path" collection are ordered so that the first element is the "oldest" position, and the last element represent the most recent position recorded by the mower.