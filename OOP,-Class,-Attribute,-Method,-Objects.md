# OOP, Class, Attribute, Method, Object

## Object-Oriented Programming

* Grady Booch defined OOP as “a method of implementation in which programs are organized as cooperative collections of objects, each of which represents an instance of some class, and whose classes are all members of a hierarchy of classes united via inheritance relationships”
* I would say OOP allows collections of related objects to perform business functions of value to customers. Those classes are best related to each other loosely, avoiding strong coupling such as inheritance. Ideally OOP class interactions are achieved through abstract interfaces. 
* OOP was seen as an improvement over functional programming approaches because of aggregation, encapsulation, data hiding, re-use, and persisting data in memory (state).
* Python language is built on C and works equally well for OOP or Functional programming

## Class

* A class consists of data members and methods. Most classes are initialized through a constructor method, that may take arguments.
* In python __init__ performs the object construction for a class. 
* Data members may be initialized in the constructor, they may be initialized in the scope of the Class itself, or initialization may be delayed until later (lazy initialization)
* Classes allow for different access to methods and data, such as public availability to everyone and private which hides information from anyone outside the class. Best practice states we should hide implementation details inside the class that others outside do not need to know to use the class.
* OOP with classes arguably improves: organization, saving information, encapsulating things that belong together, and re-use.
* If the problem you are trying to solve does not require the benefits of Classes and OOP then you may not need them and functional programming will work ok (Python supports both).


Example Class from my project:
```
class BeachFeatures:
# constructor to initialize the objects of this class
# Expected arguments are numeric values such as 0 or 1
    def __init__(self, beach, surf, picnic, volleyball, dogs, family, bonfires, boardwalk):
        self.beach = beach
        self.surf = surf
        self.picnic = picnic
        self.volleyball = volleyball
        self.dogs = dogs
        self.family = family
        self.bonfires = bonfires
        self.boardwalk = boardwalk

# return a representation of the class object
    def __repr__(self):
        return repr((self.beach, self.surf, self.picnic, self.volleyball, self.dogs, self.family, self.bonfires,
                     self.boardwalk))
```

## Method

A method is a procedure contained within a class.
Public methods can be called on instance objects of the class.
Private methods can only be called within the class itself.

## Objects
In order to use a class, we need to initialize it in the form of objects.
In some languages a class can be an abstract class that is not initialized, but used as a base class from which other classes can inherit. For example, an abstract Car class from which an SUV class inherits behavior.
A singleton is a special class that has only one object which gets shared. 
* An analogy would be me, Valen, am an instance of Human being but am a singular object instance.


## Here is an example of a function being defined and injected into an object using OOP 
```
document.getElementById("sun-button").onclick = function (){
            var forSectionContent = "";
            for(var i = 0; i <= 35; i++){
                forSectionContent += '<img class="forimage" src="https://res.cloudinary.com/grohealth/image/upload/f_auto,fl_lossy,q_auto/v1583920665/DCUK/Content/iStock-947314334-1000x600.jpg">';
            }
```
![OOP](https://user-images.githubusercontent.com/89176673/150482982-7ecf6054-2bf7-46d8-a58b-20ed2d4964c9.PNG)
