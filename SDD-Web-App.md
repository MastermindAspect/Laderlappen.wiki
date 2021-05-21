# Web Application
The web application is responsible for visualizing the mower path.<br> Besides visualizing the path of the mower,
it visualizes collision objects and the border line when encountered by the mower.<br> The data is retrieved from Firebase firestore.

## Position
The component position is the class that is used for retrieving the data from firestore.<br> Its purpose is then to transfer the data to be visualized in the browser.
```
 public class Position
    {
        [FirestoreProperty]
        public bool collision { get; set; }
        [FirestoreProperty]
        public bool onLine { get; set; }
        [FirestoreProperty]
        public double x { get; set; }
        [FirestoreProperty]
        public double y { get; set; }
    }
```

## PositionService
This component handles the data that is retrieved from firestore. It sorts the data retrieved from firestore and returns a sorted list with information containg mower path, collision, and onLine data.

## Index.Razor


## Grid library