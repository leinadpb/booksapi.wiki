Whenever you're going to run some python scripts in the database/ module, you need to be sure that circundat imports are not present. 

Go to the app.py file, located at the root directory and comment out the import for "Author" and the call to the AuthorController (which uses this import).

Then you can successfully run the python scripts in order to get some information of the database in json format.

Daniel Peña,
Software Engineer
