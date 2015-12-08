<strike>I've decided to follow the MVC pattern and create the assignment in PHP.
I decided on MVC because we have been using it a lot on the latest courses and I quite like the structure.
PHP I recently had a course in and to keep that knowledge fresh I wanted to make this project in PHP.

<strike>Model - Will be speaking to the API and getting the required values for the Map API.

<strike>Controller - Initiates the Model to speak to the APIs as well as call functions that render out the HTML.

<strike>View - Renders out the Map API with the locations given from the model.</strike>

After some discussion with a supervisor(not for this course tho) and some other students I changed my mind of how I wanted to do it.
Now I will redo whatever little I started with and only use HTML5 and JS. Why? well because I still needed JS for the map API so why not use the same language in the entire assigment?
Secondly it's supposedly easier to use JS when using the google API. 

So now my view on it is a bit diffrent so my game plan has changed, rather than have an entire MVC structure I think it's not really necessary for an assignment this size. These are the following scripts I have in mind atm (names are not final):

**Main.js** = initiates the entire application and calls on proper functions to do so. Should not require anything from any other script since it will just be running the initiation functions.

**Map.js** = contains a function that generates a google map object and sets the map to a div. Also works with **UserMail.js**.

**Authorize.js** = handles the authorization for the user (logging in on the gmail account), required parameters I am not sure of yet since I have never used the API before.

**UserMail.js** = reads the mails recived and their locations and with a function in **Map.js** places out the locations on the google map.

Changes to the plan will be specially noted for course leaders to be able to note.

UML diagram:

![Image of the UML diagram](http://i.imgur.com/tOTjR2k.png?1)


Finalized diagram(created after I completed the assignment.):

![Image of the finalized diagram](http://i.imgur.com/WvoBn9N.png)