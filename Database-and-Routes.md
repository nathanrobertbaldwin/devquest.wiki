## Database Schema

![database](https://github.com/nathanrobertbaldwin/devquest/assets/113254349/6ef850da-62b1-4c01-bc62-49c4f45591da)

## Routes

/: "GET" - This route will direct to the public directory in our react builds in the production environment for favicon or index.html requests.
 
/api/auth/: "GET" - Authenticates a user.

/api/auth/login: "POST" - Logs a user in.

/api/auth/logout: "GET" - Logs a user out.

/api/auth/signup: "POST" - Creates a new user and logs them in.

/api/auth/unauthorized: "GET" - Returns unauthorized JSON when flask-login authentication fails.

/api/characters: "POST" - Create a new character, apply character attacks, and create character save file.
 
/api/characters/<charId>: "GET" - Query for a specific character by id.

/api/characters/<int:charId>: "DELETE" - Delete a character and its save data.
 
/api/characters/<int:charId>/energy: "PUT" - Character has used an attack or rested. Update character's current energy by charId.

/api/characters/<int:charId>/sanity: "PUT" - Monster has dealt sanity damage to character. Update character sanity.

/api/characters/api/inventory/<int:itemId>/drop": "DELETE" - Remove an item from a character's inventory.
 
/api/characters/inventory/<int:itemId>: "PUT": - Toggle the equip status for an item in a character's inventory.

/api/docs: "GET" - Returns all API routes and their doc strings.
 
/api/equipment/: "POST" - Create a new equipment.

/api/equipment/<int:id>: "DELETE" - Delete an equipment.

/api/equipment/<int:itemId>: "PUT" - Edit existing equipment by id.
 
/api/gamedata/: "GET" - Query for all game data.

/api/monster/: "PUT" - Edit the current monster's hp.
  
/api/monstertemplates/: "POST" - Post a monster the monster template table.

/api/monstertemplates/<int:id>: "DELETE" - Delete a monster template.

/api/monstertemplates/<int:monsterId>: "PUT" - Edit an existing monster's template info.

/api/userdata/saves: "POST" - Create a users save file.

/api/users/: "GET" - Query for all users and returns them in a list of user dictionaries.`

/api/users/<int:id> "GET" - Query for a user by id and returns that user in a dictionary.