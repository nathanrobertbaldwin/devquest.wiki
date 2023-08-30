## Database Schema

![database](https://github.com/nathanrobertbaldwin/devquest/assets/113254349/6ef850da-62b1-4c01-bc62-49c4f45591da)

## Routes

Get /: Gets the public directory.

### Auth Routes 

GET /api/auth/: Authenticates a user.

POST /api/auth/login: Logs a user in.

GET /api/auth/logout: Logs a user out.

POST /api/auth/signup: Creates a new user and logs them in.

GET /api/auth/unauthorized: Returns unauthorized JSON when flask-login authentication fails.

### User Routes

GET /api/users/: Query for all users and returns them in a list of user dictionaries.

GET /api/users/<int:id>: Query for a user by id and returns that user in a dictionary.

### User Data Routes 

GET /api/userdata/saves: Get all saves for a user.

POST /api/userdata/saves: Create a users save file.

### Characters Routes

POST /api/characters: Create a new character, apply character attacks, and create character save file.
 
GET /api/characters/<charId>: Query for a specific character by id.

DELETE /api/characters/<int:charId>: Delete a character and its save data.
 
PUT /api/characters/<int:charId>/energy: Update character's current energy by character id.

PUT /api/characters/<int:charId>/sanity: Update character sanity by character id.

DELETE /api/characters/api/inventory/<int:itemId>/drop": Remove an item from a character's inventory.
 
PUT /api/characters/inventory/<int:itemId>: Toggle the equip status for an item in a character's inventory.

### Equipment Routes
 
POST /api/equipment/: Create a new equipment.

DELETE /api/equipment/<int:id>: Delete an equipment.

PUT /api/equipment/<int:itemId>: Edit existing equipment by id.

### Game Data Routes
 
GET /api/gamedata/: Query for all game data.

### Monster Routes

POST /api/monster/: Create a new monster.

PUT /api/monster/: Edit the current monster's hp.

### Monster Template Routes
  
POST /api/monstertemplates/: Create a new monster template.

DELETE /api/monstertemplates/<int:id>: Delete a monster template.

PUT /api/monstertemplates/<int:monsterId>: Edit an existing monster's template info.