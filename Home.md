[System Requirements](https://github.com/drewjohnson00/StarTrek/wiki/System-Requirements)

Startrek is a simple game that has been on every mainframe known to man. Not trying to improve the game, just using it as a vehicle to learn/review some technologies.

  The client will be a windows 10 WPF app. The client will make an API call to notify the server of an action (movement, firing, etc.) and will get a (presumably new) environment object as a response. Things will be changing in real time on the server however, so the client will have to poll periodically even if the user does nothing to get updates.

 The server will contain the "reality" of the game. Using .NET core (currently version 2.2) Web API to power an API that the client can call and MVC/React to display the game reality, user status, etc. I haven't decided if the server will have access to the datatbase directly or if it will get all it's information through the API. I would prefer it to call the API exclusively, but we'll see.

There will be a SQL database for storing the game information, user info, etc. Where the DB will reside and how it will be deployed is still TBD.

