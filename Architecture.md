### High level booking structure
![](https://i.imgur.com/dVdIJRE.jpeg)

### Application logic
By application logic, we mean what goes on inside the functions of the app when different data is provided to it, and how the app acts. Taking our ‘booking a slot’ example, once the geolocation data is received, the program creates a circle with a radius of 5 miles thereby giving us the circular enclosure. This is done using math libraries that convert geological coordinates to meaningful data that can be used to create an ‘imaginary circle’. This circle's information is then stored in the database. Then going through all driver entries in the database, the program determines whether or not a driver is located inside of the circle using basic math concepts of whether a point exists inside a circle. This again requires the conversion of coordinates to meaningful integers to perform the expected calculation. Once a driver is classified as ‘exists inside the circle’, they are added to a list. Once this list is populated, the API sends alerts to the drivers in the list and the first one to respond to the alert gets automatically matched to the user according to the program's logic. Like explained before, this match leads to a new entry into the database where all the information is sent from the program. The program then creates a chatroom using the data obtained from the matched people.

Figure below shows a high level representation of what goes on in the application logic for the ‘book a slot’ process.


![](https://i.imgur.com/PVamgr9.jpeg)

