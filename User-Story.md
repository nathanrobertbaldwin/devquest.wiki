# DevQuest Wiki

## User Story

### Feature: User

* All Users will be sent to a landing page login modal.
* A User with an existing account can log in. User must input correct account name and password. Incorrect information will result in errors rendered on the form.
* A new User can click "Create Account" to create a new account.
* An unregistered user can log-in with a Demo-user. The demo user will immediately be taken to a random game state so they can play immediately.
* Once logged in, a User will be redirected to their User modal. 
* User modal will be accessible at all times from the game menu button in the Nav Bar. 
* From the user menu, a User can save their current game, load another game, log out, or update their User information.

### Feature: Character

* After a User starts a new game, they will be prompted to create a new character or load an existing game.
* At character creation, Users will be able to customize their characters using a point-buy system.
* Once users create a character, they will begin the game.
* A Character's game will consist of ten levels. For the first 9 levels, Users will face random "encounters." 
* Each encounter, the Character will do battle against "monsters", i.e. common issues facing full-stack software engineers, for example, "Create a Feature" or "Squash a bug." These monsters will be represented like traditional monsters in games, with stats and a few moves they choose at random.
* For the final stage, the Character will have to battle the final boss, the "Capstone Project".
* Users will acquire stat power-ups over the course of the game. Users will be able to customize their characters by applying these power-ups to the stat of their choosing.

### Feature: Inventory

* Over the course of the game, a Character will collect equipment like "Coffee" or "Coding For Dummies" which will increase their stats.
* Users can manage their Character's inventory from the Character modal.
* The Character modal will be accessible at all times after a User has loaded a saved game or created a new game.
* Users will be able to equip and unequip Inventory items, which will modify their stats.

### Feature: Save Game

* A Character's game state will be updated locally with each change.
* The game will automatically save to server storage after each encounter, or when the User chooses to save their Character's game from the menu.
* When a User chooses to log off, their current game state will be stored on the server.
* A User can have up to three saved games. Saved games can be managed from the User's account panel.
* A User will be able to load their most recent game.

### Feature: Some Additional Feature for after Capstone