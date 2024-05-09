# Welcome to the Mobile-App-Project User Guide! <br>
For this semester, my Ionic Project for Mobile Applications Development is an app with a variety of dog information that is easy for the user to digest. It provides facts, history and a list of dog breeds.<br><br><br>

For all of the pages, the header has been styled to fit the font family that I imported and take on a different colour, in this case, purple.<br>
Each page has a back button in the top left corner, to allow the user to navigate back to the Home Page with ease.<br>
I styled the application using the '.scss' files provided in the project.<br><br>

## Page 1<br>
![image_2024-05-09_230256594](https://github.com/natashazywczyk/Mobile-App-Project/assets/128709275/8fa47030-31de-48ba-8dd6-81827e53196d)
<br>
Above you can see the Home Page I have created and designed for this project. <br>
Throughout the application, there are a handful of images of dogs scattered around. The app carries a light lilac colour and varying hues of purple.
In the paragraphs that are available to user the moment they open the app, it describes the use and meaning behind the app. At the bottom of the page, I have four buttons to allow the user to navigate through the app: information about dog history, bitesize facts about dogs, a list of dog breeds and a 'surprise'.<br><br>

For the font, I used '@import' in the "variables.scss" file, allowing me to subsequently apply a new imported font family to the entire application interface.<br>
To have the images fade in on each page of the application, I have functions in the "variables.scss" file, that change the transparency from 0 (transparent) to 1 (opaque)<br><br>

## Page 2<br>
![image_2024-05-09_230355371](https://github.com/natashazywczyk/Mobile-App-Project/assets/128709275/85cc3a73-da28-429c-b425-ca623c01fd03)
<br>
In the above screenshot, there are a few paragraphs briefing the user on the origins of the domesticated dog, and how different breeds came to be. The page carries the same font family as the Home Page. <br>
It provides the user with a back button if they want to view another page, a dog image and a link to another page detailing more dog history. <br><br>

For the button to a website, I used the 'Browser' plugin, which I imported to my project through the CMD, creating an async method to fetch the website link<br>
For the images, I used to same function created in "variables.scss", as Home Page.<br><br>

## Page 3<br>
![image_2024-05-09_230817028](https://github.com/natashazywczyk/Mobile-App-Project/assets/128709275/88f66bf6-e6be-4f93-bac3-eb0578baecb0)
<br>
Above is the second page of the application, random dog facts. The facts included in this page are small and digestible, with each fact being numbered. I chose to include the facts that I did because they are facts that most people wouldn't know. <br>
The font family is the same as the Home page.<br>


![image_2024-05-09_230837091](https://github.com/natashazywczyk/Mobile-App-Project/assets/128709275/4e44a790-2945-4f64-b1b3-b85d02af5057)
<br>
At the bottom of the page, I have a button that leads the user to a website with more facts if they click it. I used the 'Browser' plugin to be able to achieve this<br><br>

For the button, I implemented the 'Broswer' plugin, using another async function to load the URL I had manually inserted.<br><br>

## Page 4<br>
![image_2024-05-09_230854958](https://github.com/natashazywczyk/Mobile-App-Project/assets/128709275/9b90ed8f-754a-4c16-a7b4-2b37ab4b59d7)
<br>This is the third page of my application, dog breeds. After clicking the 'DOG BREEDS' button, the user is directed to a page providing a list of some household dogs.<br>
By using an API, I read in dog breeds into an array so that the breeds could then be displayed to the user. Per breed, there is an image of said breed, to give the user a clear example. <br>
There are over 80 breeds included in the breed lsit.<br><br>

For the array, I made a function to parse the API dog breed starting letter, to a capitalised version.<br><br>


## Page 5<br>

![image_2024-05-09_230920399](https://github.com/natashazywczyk/Mobile-App-Project/assets/128709275/d8924031-e347-46a0-bdd4-6da07dbce0f4)
<br>
After clicking on the 'CLICK FOR A SURPRISE' button, the user is then sent to this page. Two pictures of dogs appear, both with a button above. If the user clicks the 'PET' button, the amount of times the user clicked 'PET' is displayed and updated.<br>
The amount of clicks each button had been pressed is stored within the website<br><br>

For the data persistence, I used '.localStorage' which stores the value, in this case the number of clicks, to the local storage of the PC/Laptop or sites on that same computer.<br>
