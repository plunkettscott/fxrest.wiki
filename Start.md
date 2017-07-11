
# Getting Started with FXRest
FXRest is an easy-to-use REST client for FXServer, however, it's capabilities require some basic knowledge in how REST API's work. This getting started guide assumes that you hold the knowledge to manipulate a REST API outside of this client. If you don't know how to manipulate or build a REST API, please see [this link](http://www.restapitutorial.com/).

### Table of Contents
- [A Look at Our Example API](#a-look-at-our-example-api)
- [Build an API Call to a Resource](#build-an-api-call-to-a-resource)

#### A Look at Our Example API
Every REST Call starts with a Resource. A resource is an API endpoint that is called to retrieve data of a specific type. For the rest of this 'Getting Started' document we are going to assume a REST API with a players endpoint used to retrieve players within our database. Here's the API:


- Host: http://api.mywebsite.com
- Path: /api/v1/
  - Note the trailing slash ( / ). This is required, otherwise must be instered in each resource which is not fluent.

| Method                  | Resource              | Full Path (Non-Working Links)                           | Description                               |
|:------------------------|:---------------------:| ----------------------------------------| ------------------------------------------|
| __*GET*__               | *players*             | http://api.mywebsite.com/api/v1/players | Displays a listing of Players.            |
| __*POST*__              | *players*             | http://api.mywebsite.com/api/v1/players | Used to create a Player in the database.  |
| __*GET*__               | *players/{id}*        | http://api.mywebsite.com/api/v1/players/1 | Used to retrieve the specified player by id from the database.                                 |
| __*POST*__              | *players/{id}*        | http://api.mywebsite.com/api/v1/players/1 | Used to update the specified player by id. |
| __*DELETE*__            | *players/{id}*        | http://api.mywebsite.com/api/v1/players/1 | Used to delete a player from the database by the specified id. |


#### Build an API Call to a Resource

To get started, we are going to create a user who has just joined out server. This will store their data. This can be done in two ways specific to FXRest. The first, by creating a resource directly using the REST Builder. The second, creating a resource and storing it directly into a Model (we will discuss this later). Let's create a new player using the REST Builder. For this, we will use the [`Create()`](create) method.

```lua

  -- Callback functions from every FXRest call, should have three parameters -
  -- 1) Whether the API transaction was successful or not
  -- 2) If the transaction was successful (true), this will be a Lua table of the JSON data returned from the resource. If the transaction failed, this will be the HTTP Status Code returned from the API.
  -- 3) The Headers, this is the resulting headers sent in response to the API call.
  local function myCallback(s, ref, headers)
    if s then
      print('request was successful. server returned:')
      print(json.encode(ref))
    else
      print('request failed with status code ' .. ref)
    end
  end

  -- Create by manually passing data to the Create function:
  local NewPlayer = REST.Resource('players'):Create(myCallback, {
    steam_id = GetPlayerIdentifiers(source)[1],
    name = GetPlayerName(source)
  })

  -- Create by providing data properties one-by-one:
  local NewPlayer = REST.Resource('players')
  NewPlayer:Prop('steam_id', GetPlayerIdentifiers(source)[1])
  NewPlayer:Prop('name', GetPlayerName(source))
  NewPlayer:Create(myCallback)

  -- Create by providing data properties as a table, outside of the Create function:
  local NewPlayer = Rest.Resource('players')
  NewPlayer:Props({
    steam_id = GetPlayerIdentifiers(source)[1],
    name = GetPlayerName(source)
  })
  NewPlayer:Create(myCallback)

```

If the player already exists in the database, you can use the [`Get()`](get) method to retrieve the data from the API. Here's how that might look. For this example, we are going to retrieve the player with the ID of 1.

```lua

  -- REST Builder has 2 resouce builder methods:
  -- One( id: 1 ) : Gets a single endpoint. This generates /players/1
  -- All( endpoint: 'bans' ) : Gets an endpoint: /players/bans
  -- Others are to come...
  -- These are generally just to make reading your API string easier.

  -- Use One() to get /players/1 from your API and send it to the callback function.
  local ExistingPlayer = REST.Resource('players'):One(1):Get(myCallback)

  -- Use the overload parameter on Resource() to get /players/1 and send it to the callback function.
  local ExistingPlayer = REST.Resource('players', 1):Get(myCallback)

```
