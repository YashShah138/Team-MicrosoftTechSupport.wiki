# Valen - (Beach Guessing Game)
Add content here...

***
***

# Yash - (Beach Map)

<img width="672" alt="Screen Shot 2022-02-11 at 11 38 40 AM" src="https://user-images.githubusercontent.com/89223735/153658252-582dfacd-e0d4-4078-8d97-f60fcf2cbc27.png"> / 
<img width="906" alt="Screen Shot 2022-02-11 at 11 38 58 AM" src="https://user-images.githubusercontent.com/89223735/153658284-7f7b3db7-f99f-4685-9e12-84bde39c531e.png"> / 
<img width="803" alt="Screen Shot 2022-02-11 at 11 41 57 AM" src="https://user-images.githubusercontent.com/89223735/153658691-034f5789-cc71-4d6f-8304-c131800628bf.png"> / 
<img width="1152" alt="Screen Shot 2022-02-11 at 11 40 00 AM" src="https://user-images.githubusercontent.com/89223735/153658420-a484a503-7275-4b42-82b8-7286e3e73b3d.png"> / 
 I got 2/3 because I missread the answer. I thought it meant that it it breaks up the pieces in small bits. But it meant exponentially decreasing.

# Avinh - Wordle Game
Add content here...

***
***

# Jay - (API Search Feature)
Add content here...
3ai. My feature is an API which has a search feature which is intended to receive the JSON data of a Surfing API and get the stats  when you type in a keyword in the search bar.

aii. The functionality will take the user input and find a keyword using the input text button on HTML. The JSON data automatically iterates the code, which will be called upon through an if else function. In the if else function I will make it so that if there is not an value in the API which the user searches up, an error message will pop up. 

aiii. The input will be taken from a 

***
***

# Akhil - Site Search Feature - [Video Link](#)
### 3A 
**Overall purpose:** Navigate our Beach Resource Website easier by searching for pages.
**Functionality/Input:** Input text and submit into a search bar which returns a rendered html page based on what was searched for. Inputted invalid request for a page that does not exist, and an error message is displayed with a prompt that includes and example of what to search for.
**Input/Output:** Text is inputted, rendered html page or error message is outputted.

### 3B
Storing Data in a List:

<img width="584" alt="Screen Shot 2022-02-14 at 11 07 01 AM" src="https://user-images.githubusercontent.com/89219514/153929719-5b4d9f67-8d41-403a-8c74-a664aaa18083.png">

Using the Data:

<img width="1011" alt="Screen Shot 2022-02-14 at 11 08 21 AM" src="https://user-images.githubusercontent.com/89219514/153929873-dbe1e322-4932-439a-a93c-4df032a9a401.png">

The list being used in this example is beachPages. The other lists can be used by changing the function's used parameter value. The data in the list is organized as a dictionary, and each item in the list represents the name of one of the beach pages and its corresponding url. The list is used to manage complexity by organizing all of the pages into a list which can be iterated through. This makes searching for the desired list easy by iterating through each item and checking whether it matches the user's input. Without using a list like this, searching all of the pages and their url's would not be possible. 

### 3C
Procedure:

<img width="1006" alt="Screen Shot 2022-02-14 at 11 16 09 AM" src="https://user-images.githubusercontent.com/89219514/153930922-2a556827-2c0a-4f89-8ef5-7f26c0caaa15.png">

Calling the procedure:

<img width="837" alt="Screen Shot 2022-02-14 at 11 17 17 AM" src="https://user-images.githubusercontent.com/89219514/153931049-79f06f38-2d21-4406-ae52-1d51f728f3e2.png">

The general function of the procedure recognizes the user's input into a text box, searches the dictionary for a matching beach page, and returns the link of the page. 

**Detailed Description:** variable "x" contains the dictionary data as JSON information. Variable "input" gets user's input from the html search bar with the id "beachsearch". The input is turned to lowercase to prevent case sensitivity. A for loop sets an index marker at position 0, and loops the following instructions _n_ number of times where _n_ is the length of the list "beachPages": The algorithm checks if the substring of the input from index 0 to the length of the input matches any item in the dictionary using the same substring method. This allows a valid return even if the user does not enter the entire name of the page. If true, variable "link" gets assigned the corresponding url page and is returned. If none of the items in the list match the input, and error message is displayed, and gives and example using a random number function to pick a random index in the valid list to display as an example.

### 3D
**Call 1:** Search bar takes input of "Del Mar Beach", while function takes parameter "beachPages", and submit button is pressed. Condition tested by the first call is if the input matches an item in the "beachPages" list. Result of this call would return a rendered page with the url "/del-mar-beach/", and display the page. 

**Call 2:** Search bar takes input of "Pacific Beach", while function takes parameter "aboutPages", and submit button is pressed. Condition tested by second call is if the input matches an item in the "aboutPages" list. Result of the call would not find a matching page in the list, and run the error code block, by returning the same page, and displaying an error message saying, "Page Does Not Exist. Please search for pages similar to: " and provides a random example of a page in "aboutPages".
