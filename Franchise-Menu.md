# Instructions

These options will allow you to create, read, update and delete _**Franchises**_

***
### Adding
Adding will prompt the user to input data for the following fields:
* Name
* Publisher
* Worth
* Genre
#
This will be taken and added to an array with the id being set automatically and the activity field will default to false,
an empty set of games will also be made for users to store games in later.

### Updating
Updating will prompt the user with a list of all stored franchises and ask them to choose the id of one, then they will be required
to enter data for the new name, publisher, worth and genre fields.

### Deleting
Deleting will prompt the user with a list of all stored franchises and ask them to choose the id of one that will then be promptly removed from
the array.

### Listing
Simply lists all franchises that are currently stored

### Adjusting Active Status
This will prompt the user with a list of all stored franchises and ask them to choose the id of one, then they will be asked if they
are certain they want to change the status, which they can confirm by typing y and hitting enter. This will set the franchise, if inactive, to active and if they are active then it will both change their status to inactive and set all their games production statuses to not being produced.