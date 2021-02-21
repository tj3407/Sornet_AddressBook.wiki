# Address Book Application

## A. Description
### State of System
This is a fully functional application that creates an instance of an Address Book where users can perform certain operations against. Operations include adding an entry, removing an entry, reading an entry from a file, finding an entry and listing an entry. 

On application start, the user is prompted for a list of options to perform any of the operations on an Address Book instance. The user is allowed to perform any number of operations until the option to quit is chosen.

Since the AddressBook collection can have any number of entries, this application uses an ArrayList to store address entries in order to take advantage of its dynamic sizing properties. Also with an ArrayList, the following runtime can be achieved:

add: O(1) - constant time
remove: O(n) - linear time
find: O(n) - linear time

### List of Classes
AddressBookApplication
- class which contains the main application to run the app

AddressBook
- class which creates an instance of an AddressBook collection and methods to perform operations against the collection

AddressEntry
- class which creates an instance of a single AddressEntry that will be added to an AddressBook collection

Menu
- class which contains the prompts for retrieving AddressEntry from the user via System input

## B. JavaDoc URL
[http://csweb01.csueastbay.edu/~bc9762/javadoc](http://csweb01.csueastbay.edu/~bc9762/javadoc)

## C. UML Design
![Address Book UML](http://csweb01.csueastbay.edu/~bc9762/assets/images/UMLClassDiagram.png)

## D. Working Screenshots
![Read from file](http://csweb01.csueastbay.edu/~bc9762/assets/images/D1-A.png)
![List from file](http://csweb01.csueastbay.edu/~bc9762/assets/images/D1-B.png)
![Add an entry](http://csweb01.csueastbay.edu/~bc9762/assets/images/D2-A.png)
![List after adding entry](http://csweb01.csueastbay.edu/~bc9762/assets/images/D2-B.png)
![Remove entry](http://csweb01.csueastbay.edu/~bc9762/assets/images/D3-A.png)
![List after removing](http://csweb01.csueastbay.edu/~bc9762/assets/images/D3-B.png)
![Find an entry](http://csweb01.csueastbay.edu/~bc9762/assets/images/D4.png)
![Quit application](http://csweb01.csueastbay.edu/~bc9762/assets/images/D5.png)

## E. Commit History
![commit history 1](http://csweb01.csueastbay.edu/~bc9762/assets/images/commit-history1.png)
![Commit History 2](http://csweb01.csueastbay.edu/~bc9762/assets/images/commit_history2.png)
![Commit History 3](http://csweb01.csueastbay.edu/~bc9762/assets/images/commit_history3.png)
![Commit History 4](http://csweb01.csueastbay.edu/~bc9762/assets/images/commit_history4.png)
![Commit History 5](http://csweb01.csueastbay.edu/~bc9762/assets/images/commit_history5.png)

## F. Demo
[Youtube Presentation](https://youtu.be/bGhzHYtVRDw)