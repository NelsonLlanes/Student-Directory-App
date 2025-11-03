 logic and ES6 features

i use a async function to load first the loca storage
    case there is something returning as a storage array, case no empty array.

    also making it a set() in namesBack.
    returning both namesBack and storage (new name "names")

declaring variables an getting elements from html

calling appendStorage() function.
    -going throuth stored arr to split it and convert to an object
    -create html elementes, add the content with the values and append to html content.


first event listener to the submit button.
    prevent default
    add input values to variables fName, Lname and grade

    call to check() function.

saveBtn eventListener
    - add names set() to local storage haz a string. if already exist overwrite.
    call average() function to update average


delete  button event listener.
    prevent default
    clean localStorage
    erage content of html contet 
    erase error html content
    erase names set()
    call average() function to update average

calling to average() function.
    -declare sum=0
    -conver names = set() as a array and then object
    taking the grades to add it to the sum and then take the average grade from them. 
    -add it to the html aboce the <main> tag

function check()
    -add inputs values to object fullnamem
    -if names set() has the values of fullname
    show error name is already added
    -if no add to the set()

    -call average() functio to update 

function append()
    -take elements from html
    -create elementes
    -add content
    -added to the content html

function appendStorage()
    -take stored array from local storage. split it and convert in to an object
    -add the obj to the content html

catch err from loadlocalstorage

call addionaldata() async funtion()
    -fetch from the url
    -conver the fetch into a jason objc data
    -going through the array of objects and adding it to the html content as a table.
    at the end ad a count of the total of display users.


    ES6 FEATURES ON THE ASSIGMENT
    LET / CONST DECLARING
    SET(): COLLECTION
    DESTRUCTURING WHEN SPLIT
    TEMPLATE WITH "  ` S${}  `  "
    SPREAD OPERATOR
    ForEach
    async funtion and await in fetch y response.json().




