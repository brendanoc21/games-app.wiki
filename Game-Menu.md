# Instructions

These options will allow you to create, read, update and delete _**Games**_ within a Franchise

***
### Adding
Adding will prompt the user with a list of all stored franchises and ask them to input the id of the one they want to add to, they will then be asked to input data for the following fields:
* Name
* Price
#
This will be taken and added to a set within the selected Franchise, with the id being set automatically and the produced field will default to false.

### Updating
Updating will prompt the user with a list of all stored franchises and ask them to choose the id of one, then they will be prompted with a list of the games within the chosen franchise and have to choose the id of the game to update. Finally they will be asked to enter data for the new name and price fields.

### Deleting
Deleting will prompt the user with a list of all stored franchises and ask them to choose the id of one, then they will be prompted with a list of the games within the chosen franchise and have to choose the id of the game to delete, after which it will be removed from the Franchise.

### Listing
Simply lists all games that are currently stored with their respective Franchises appended to the top.

### Adjusting Production Status
This will prompt the user with a list of active stored franchises and ask them to choose the id of one, they can only make games produced if they are in an active franchise. Then they will be prompted with a list of the games within the chosen franchise and have to choose the id of the game to adjust. Then they will be asked if they are certain they want to change the status, which they can confirm by typing y and hitting enter. This will set the game, if not produced, to produced and if they are produced then it will change their status to not produced.