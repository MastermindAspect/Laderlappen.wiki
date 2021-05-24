# Web Application
The web application is responsible for visualizing the mower path.<br> Besides visualizing the path of the mower,
it visualizes collision objects and the border line when encountered by the mower.<br> The data is retrieved from Firebase firestore.
The web application is built with the Blazor framework which is based on C#. 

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
Index.Raxor creates our canvas/map and handles the data that needs to be visualized then sends the data to the Grid Library which paints the canvas with the coordinates. Below the GetPos function is shown, it retrieves the mower position, collision and onLine data and forwards it to the canvas
```
   private async Task GetPos()
    {
        while (true)
        {
            positions = await positionService.GetPositionsAsync();
            for (int i = 0; i < positions.Count; i++)
            {
                try
                {
                    await JS.InvokeAsync<string>("addMowerPos", positions[i].x, positions[i].y, positions[i].collision, positions[i].onLine);
                }
                catch
                {

                }
            }
            await Task.Delay(1000);
        }
    }
```
## Grid library
This is a JS library that is used to draw the grid for the visualization. The library has one method that is called by using JSInterop from index.Razor. This function changes the color of the dots on the grid depending on what has happened to the mower. Blue for mower coordinate, red for collision and yellow for the border line. see function addMowerPos below.

```
function addMowerPos(x, y, collision, onLine) {
    if (onLine == true) {
        grid.addCircle(x, y, 0.25, { "colour": "yellow", "fill": true });
    }
    else if (collision == true) {
        grid.addCircle(x, y, 0.25, { "colour": "red", "fill": true });
    } else {
        grid.addCircle(x, y, 0.25, { "colour": "blue", "fill": true });
    }
```