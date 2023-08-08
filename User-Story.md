# DevQuest Wiki

## User Story

### Landing Page

* All users will be sent to a landing page.
* A user with an existing account can log in. User must input correct account name and password. Incorrect information will result in errors rendered on the form.
* A new user can click "Create Account" to create a new account.

### Demo User

* An unregistered user can log-in with a Demo-user. The demo user will immediately be taken to a random game state so they can play immediately.

### User Menu

* Once logged in, a User will be redirected to their User modal. This User modal will be accessible at all times from the game menu button in the Nav Bar. From the user menu, a User can save their current game, load another game, or log out.

### Playing the Game

* After a User starts a new game, they will be greeted with the Create Character feature.
* Users will be able to customize their characters using a point-buy system, distributing attributes between a few categories.
* Once they create a character, they will begin the game.
* A game will consist of ten levels. For the first four levels, Users will face "encounters." 
* Each encounter, the User will do battle against "monsters", i.e. common issues facing full-stack software engineers, for example, "Create a Feature" or "Squash a bug." 
* For the final stage, the User will have to battle the final boss, the "Capstone Project"
* These monsters will be represented like traditional monsters in games, with stats and a few moves they choose at random.

### Character Customization

* Users will acquire stat power-ups over the course of the game. Users will be able to customize their characters by applying these power-ups to the stat of their choosing.

### Inventory

* Over the course of the game, a User will collect equipment like "Coffee" or "Coding For Dummies" which will increase their stats.
* Users can manage their inventory from the inventory modal.
* Users will equip items to their characters, which will update their stats.

### Endgame

* If the User loses all HP, or they fail to complete the game before the project deadline (turn counter), they will lose.
* If a user completes all five stages before the project deadline, they will win the game.

### Save Game

* A user's game state will be updated locally with each change.
* The game will automatically save to server storage after each encounter, or when the user chooses to save their game from the menu.
* When a user chooses to log off, their current game state will stored on the server.
* A user can have up to three saved games. Saved games can be managed from the User's account panel.
* A user will be able to load their most recent game.

### Exiting The Game

A Player can choose to exit the game from the game menu modal. They will be warned with a message that "All unsaved data will be lost" and prompted to save.