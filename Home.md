# Background 

Original repository & code created by Falco Nogatz. 

The [presentation](http://fnogatz.github.io/talks/webeng12-geospatial-app/#1) can be found [here](http://fnogatz.github.io/talks/webeng12-geospatial-app/#1). 

## Original README Summary


> This is an example implementation of a location-based service to demonstrate the 
> power of MongoDB, node.js and  Websockets. It provides three basic services/pages:
>
> Check-in from the user's actual position (determined via the HTML5 Geolocation API)
> Show the current checkin-ins live
> Check-in to a location nearby the user's position
>
> As example locations the user can check-in, this demo application uses the bus stops 
> of the city of Ulm, provided by UlmApi under CC BY-SA 3.0. The first two services 
> can be used without these data, but make sure to zoom to your current location in 
> the map, as Ulm, Germany will be preselected. You might check-in to Ulm's locations 
> from anywhere else - MongoDB's geospatial index will find the nearest bus stop at 
> Ulm even if it's miles away.
