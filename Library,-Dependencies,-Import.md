# Library 

* A Library is a collection of prewritten code.
* Ideally the collection is cohesive meaning its a collection of things that belong together and perform related jobs
* Dependencies occur when one library depends on another library 
* If a library is well designed it is okay for our code to include and depend on it to work. This is called being cohesive.
* A Library may include configuration data and documentation on how to use the library. 
* More modern libraries are called services and these services separate configuration data from the code used to build the service (see 12-factor app)
 
# Import, Dependency

* Libraries are imported into code to enable them to be re-used. 
* This is common practice and can save a lot of time so developers are not re-creating work (re-inventing the wheel)
* Importing and using a library creates a dependency between the library and the code using it.

Example:
Py is a Python Library
Import takes Py from Python and it becomes a dependency
Import Py
![Code Library](https://res.cloudinary.com/practicaldev/image/fetch/s--FXVCnd6b--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://dev-to-uploads.s3.amazonaws.com/uploads/articles/jndx1petro01mo9q62ow.jpg)

## Dependencies

* When code is not well-organized dependencies can become entangled and complex, making it hard to maintain and test
* We need to constantly manage method and class level dependencies as well as library level to avoid creating nightmare dependencies
* Reference: [Spaghetti ](https://www.google.com/imgres?imgurl=http%3A%2F%2Fedmundkirwan.com%2Fimage%2Fcommon%2Fcomparison.png&imgrefurl=http%3A%2F%2Fwww.edmundkirwan.com%2Fgeneral%2Fspaghetti.html&tbnid=6I6VLyND8Dev1M&vet=12ahUKEwji8K_q1sj1AhUxIMUKHQA3CicQMygHegUIARDpAQ..i&docid=KKGmEmlZCsnsIM&w=600&h=233&itg=1&q=spaghetti%20code%20image&ved=2ahUKEwji8K_q1sj1AhUxIMUKHQA3CicQMygHegUIARDpAQ)

![Library Dependencies](http://edmundkirwan.com/image/common/comparison.png)
***

## Circular Dependency

* A circular dependency can be identified and re-designed to avoid between software components.
* Remove dependencies by introducing abstract interfaces between the two dependent things
* For libraries, separate out whatever the two depend on into a new library so it's no longer circular
* Consider the chicken and egg problem as an analogy.
* A chicken is needed to lay eggs, and eggs need chickens to hatch them. 
* Chicken and Egg have a circular dependency on each other that we cannot fix with abstract interfaces
* given our current knowledge of Chickens and Eggs, it is an unsolvable dependency
 
![Chicken Egg Dependency Loop](https://drek4537l1klr.cloudfront.net/seemann2/Figures/06-12.png)
