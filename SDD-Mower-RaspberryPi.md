# Raspberry Pi

# Code-structure

## Local storage

In order to save the path of the mower even if a disconnect occurs, a local database has been implemented on the raspberry pi. MongoDB, a NoSQL database is used. MongoDB stores the data in collections consisting of documents. The reason why we are using a NoSQL database is because we are using Firebase as our main database. Since Firebase is also a NoSQL database, it is much easier when we want to sync the the two databases if both have the same structure.