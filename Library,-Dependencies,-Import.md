# Library 

* A Library is a collection of prewritten code.
* Ideally the collection is cohesive meaning its a collection of things that belong together and perform related jobs
* Dependencies occur when one library depends on another library 
* If a library is well designed it is okay for our code to include and depend on it to work. This is called being cohesive.
* A Library may include configuration data and documentation on how to use the library. 
* More modern libraries are called services and these services separate configuration data from the code used to build the service (see 12-factor app)
 
Example:
Py is a Python Library
Import takes Py from Python and it becomes a dependency
Import Py
![Code Library](https://res.cloudinary.com/practicaldev/image/fetch/s--FXVCnd6b--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://dev-to-uploads.s3.amazonaws.com/uploads/articles/jndx1petro01mo9q62ow.jpg)


***

* Analogy of a circular customer dependency  
> You are dependent on banks to lend money for expensive purchases like a car or a house.
> The bank can't function without us borrowing their money so it is dependent on the borrower.
