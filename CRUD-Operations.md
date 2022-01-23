# Create, Read, Update, Delete

* CRUD operations refer to input and output activities with a device such as file storage or a database.
* In HTTP web actions, the GET (read), PUT (create and update), and DELETE (delete) methods are also CRUD operations. Examples of each case are described below.

## Create

* An example of a Create operation would be creating a new file in the file system or creating a new table in a database.
* An HTTP PUT where nothing exists

## Read

* Reading input from a file in a file system. 
* Performing a database query such as using a SQL SELECT
* An HTTP GET

The example performs a GET request on a URL 
```
curl https://www.keycdn.com
```

## Update

* Appending to the end of a file
* Performing a SQL UPDATE on a database
* An HTTP PUT


# Delete

* Deleting portions of a file or an entire file
* Performing a SQL DELETE on a database 
* An HTTP DELETE

Example of HTTP DELETE
```
curl --request DELETE https://mywebsite.com/
```