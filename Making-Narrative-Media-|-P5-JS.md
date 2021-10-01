# Basics
P5.js is a JavaScript library for creative coding. Using the metaphor of a sketch, p5.js has a full set of drawing functionality. However, you’re not limited to your drawing canvas. You can think of your whole browser page as your sketch, including HTML5 objects for text, input, video, webcam, and sound.
### Getting Started 
* The easiest way to start using p5.js is to set up a new project using this [Editor](https://editor.p5js.org/) 
* You can also use p5.js with editors like Sublime Text, Brackets, and Atom. [Learn more](https://p5js.org/get-started/#settingUp) 
* Projects created using the web editor can be saved and uploaded 

### HTML & Javascript 
P5.js uses javascript to create and manipulate elements using the HTML DOM model. Learn more about how DOM works by clicking through [this tutorial](https://www.w3schools.com/js/js_htmldom.asp)  

## Resources 
### References 
The [Reference](https://p5js.org/reference/) page details all of the available functions in p5.js, but here are some basic things that can be done 
* Create objects in the form of shapes, lines, points, curves, planes etc.
* Change and read in colors for objects 
* Alter display: background colors and settings, window width, cursor properties, pixel density, frame rate  
* Manipulate & create DOM objects (i.e. creating sliders, buttons, hiding elements, create divs etc) 
* Sort, shuffle, and reverse [Arrays](https://p5js.org/examples/arrays-array.html) 
* Handle "events" based on input from keyboard and mouse 
* Create, load, and manipulate images 
* Grab text from the web and local machine 

### Examples 
The [Examples](https://p5js.org/examples/) page contains a wealth of examples that you can use to get started in exploring p5.js. Examples of starter tutorials are:  
1. Tips on [Loops](https://p5js.org/examples/structure-loop.html) demo 
2. Using [Redraw](https://p5js.org/examples/structure-redraw.html)
3. Creating[Shape primitives](https://p5js.org/examples/form-shape-primitives.html)
4. Creating [3D primitives](https://p5js.org/examples/form-3d-primitives.html) shapes 
5. [Rollover](https://p5js.org/examples/input-rollover.html) 
6. [Mouse 1D](https://p5js.org/examples/input-mouse-1d.html)
7. [Keyboard](https://p5js.org/examples/input-keyboard.html)
 
***
## Lab 4: Building Blocks for Narrative Projects

The "Making Narrative Media" project asks you to create a text-based interaction that allows the user to "tune-in" to an unfolding narrative. It requires at least one user input that impacts the text or interaction with the narrative itself. This lab is about constructing the basics of what is needed to complete project 1. After today's lab, everyone should have a working user input that engages with some on-screen content (the narrative doesn't have to be fleshed out today, filler text works fine). 

[[https://assets.justinmind.com/wp-content/uploads/2020/08/user-flows-paths-information-architecture.png]]

### Step 1: Mapping out the flow
Let's take 15-20 minutes to draw out an initial flow of the interaction for this project. From start to finish, determine where your text data will come from, what the first thing the user sees will be, the user input, and the resulting actions from user input (i.e. when a button is clicked, the text disappears for five seconds before transitioning to new text). 

### Step 2: Reading in the text 
Now that we have an idea of the step-by-step interaction, we move into reading in and manipulating the narrative text. For this example, we'll use a text file that will be loaded into our p5.js assets using using the [loadStrings() function](https://p5js.org/reference/#/p5/loadStrings). 
1. Navigate to the [lorenipsum.io ](https://loremipsum.io/) site to generate a few paragraphs of filler text. 
2. Create a text file and paste the filler text. Make sure to have one full space between each paragraph. 
3. Upload the text file to your project in the p5.js editor 
4. To load and display the text, follow the second example here [loadStrings() function](https://p5js.org/reference/#/p5/loadStrings) that provides a callback function for handling the text. Remember that the loadStrings() function creates an array of strings of the individual lines in your text file. Your code should look something like this:

let result; 
let narrative;
let textCounter; 

function preload() {

  result = loadStrings('assets/narrative.txt');

}

function setup() {

  textCounter = 0;

  narrative = result[textCounter];

}

function draw(){

  background(200);

  text(narrative, 10, 10, 80, 80);

}

function pickString(result) {

  // increment to the next paragraph in the results array 

  textCounter++;

  // choose the text at the current index in our results array

  narrative = result[textCounter];

}

### Step 3: User Input 
We have now read in the text input and defined a function that moves us through the text file when called. Lets create the user input(s) that control the pickString function. For [reference](https://p5js.org/reference/), input types vary from radio buttons to sliders, checkboxes, text input etc. This example uses a [slider](https://p5js.org/reference/#/p5/createSlider), but you should replace the slider logic with your own input. When the slider's value changes, pickString is called to take us forward or backwards in the narrative. 

1. add let slider and let sliderValue to our variables 

2. add the following lines to the setup() function 
slider = createSlider(0, 360, 60, 40);
slider.position(10, 10);
slider.style('width', '80px');
slider.input(pickString); // when the slider receives input, pickString is called

3. now let's modify pickString 

***
## Lab 2 (8/3/21): Pulling text from the web with APIs
For those who want to experiment with APIs, you can follow along with some of the videos here while practicing writing your own sketches. Some examples below include starter code from the class Github, others point you to videos. You will need to register for an API key when using most APIs. see the documentation for any API you plan to use for instructions on obtaining a key.
_There is a detailed series on using APIs with P5.js that everyone should reference. A good place to start is the_ [Introduction to Data and APIs in Javascript - p5.js Tutorial](https://www.youtube.com/watch?v=rJaXOFfwGVw&vl=en)
 
### Getting Started: Understanding the Editor 
1. Navigate to the p5.js [Editor](https://editor.p5js.org/) 
2. The editor is composed to two components, the place where you edit the code for you sketch, and a window that shows you a preview of your sketch 
3. Click Sign Up to create an account (you won’t be able to save your project without an account
4. After creating an account, you’ll notice that you can now save and share your files. you can share your source code, a full screen version of your sketch, or embed your sketch in another webpage 
5. P5.js automatically names your project once it is saved for the first time. You’ll need to rename it by clicking the edit button beside the file name 
6. Click the Settings icon to change the theme for the editor, text size etc. 

**Your First Script (5-10 mins)**
Open the p5.js Editor here and work through the example on the [Getting Started](https://p5js.org/get-started/) page 

### EX 1: Getting input from the user, then using wordnik API to grab similar words. 

**api**:Before you can sign up for a Wordnik API key, you will need a Wordnik username (which you can get [here](https://www.wordnik.com/signup)). Once you have your Wordnik username, use it to sign up for an API key [here](https://developer.wordnik.com/#signUpForm).

**resources**: [Wordnik API and JS - p5.js Tutorial](https://www.youtube.com/watch?v=YsgdUaOrFnQ&list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r&index=8) & [The Coding Train website](https://thecodingtrain.com/Tutorials/10-working-with-data/10.1-introduction.html)

**starter code**: This example gets a word from the user, then uses the API to grab a related word. If the user continues to press submit, the previous related word will be queried to grab a word that is related to it.   Grab the code from our github > p5.js > user input (with APIs) > EX1  and copy the code from the sketch.js file into your editor

**tasks**: 
1. Get the definition for a given word using wordnik api :
* Visit the [wordnik api page](https://developer.wordnik.com/docs#!/word/)  and click definitions 
* Enter a word into the appropriate box, then click “try it out” 
* You will be given a “request url”. Copy the last segment of the url (starting at **/definitions**) 
* At the top of the sketch, define a new variable string called url3 and paste the url segment into the url3 variable 
* Define another variable called definition
* Inside the askWordnik function, copy and paste this line loadJSON(url1 + input.value() + url2, gotData); and replace **url2** with **url3** (so now you have a query that gets the definition instead of a related word) 
* Do the same for the second JSON call in the askWordnik function
* Inside the askWordnik function, change this line word = data[index1].words[index2]; by replacing word with the definition variable
* In the draw function, change this line text(word, xpos, ypos, width, height); by replacing word with the definition variable 


***

### EX 2: Getting a word from the user, then using NYTimes API to find articles about the user’s word.** 

**api**: Visit the [NYTimes developer site](https://developer.nytimes.com/get-started) to sign up for an API key (the code from the Coding Train github contains an api key that may work while you wait on your own key)

**resources**: [New York Times API and Javascript - p5.js Tutorial](https://www.youtube.com/watch?v=IMne3LY4bks&list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r&index=9) 

**code**: Starter code on Coding Train github (will need to be modified) 

**tasks**: 
* Follow along with the linked tutorial to create a basic sketch that uses the NYTimes api
* Get user input 
* Modify the code to take in user input (reference EX 1 code above)
change your code so at it uses the users input for the NYTimes query (can also reference EX 1 code for this) 
* Inside the gotData function, modify which data from the query is displa

***

### Ex 3
Check out this video on [using the wikipedia api with p5.js](https://www.youtube.com/watch?v=RPz75gcHj18&list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r&index=12) . 
Modify it to take in user input, and add code to transform the text 

**resources** : [wikipedia api ](https://www.youtube.com/redirect?q=https%3A%2F%2Fwww.mediawiki.org%2Fwiki%2FAPI%3AMain_page&redir_token=QUFFLUhqbXZzVmZibUdlRFpNWEVSYWoyZVVfemNMRzR5UXxBQ3Jtc0tsaEVZMUp0WS1PYkNwUkFkcUVpeERHN0FuZzdOUXlheGRkNmY2VTVsV3hTYjFjZ0FCQmdNUVVoeGhIbmN4a3VnbGRKUGJOelFSYTVNcUJCMEFVQVFSQy1OZnVpTzdKQXd3Y0M1bWFEV0oxYmNXOHhubw%3D%3D&event=video_description&v=RPz75gcHj18) help 
 
***

## Lab 2 (8/10/21): Extending Knowledge + Adding Functionality
### Part 1: 
Walk through each of the following tutorials listed below. These examples will explain relevant concepts and how to integrate them into your projects. Please read through these pages thoroughly, and visit [https://p5js.org/learn/](https://p5js.org/learn/) to access other tutorials 

#### **[Coordinate System & Shapes](https://p5js.org/learn/coordinate-system-and-shapes.html)** 
This tutorial covers the basics of how the coordinate system works, the drawing of lines and shapes in relation to the coordinate system, and the various methods for aligning and manipulating the placement of objects within the grid.  

#### **[Program flow](https://p5js.org/learn/program-flow.html)**
This tutorial covers crucial topics that inform the understanding of using conditional logic along with the built-in functions in p5.js
* branching 
* loops 
* using the noLoop, loop(), and redraw() functions
* asynchronous events & interactive event listeners 
* loading JSON & APIs
* useful built-in callback functions 

#### **[Interactivity](https://p5js.org/learn/interactivity.html)**
This tutorial covers these concepts in depth:
* using and manipulating mouse data
* working with mouse buttons
* using keyboard data, + key codes and keyboard data specifics
* handling mouse & keyboard events 
* handling event flow & manipulating the cursor 

#### **[Beyond the canvas](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)**
This tutorials covers the following concepts: 
* pointers and methods 
* creating dynamic html elements 
* creating HTML images & HTML media elements 
* element-specific event listeners 
* setting styling properties for elements 
* using a CSS stylesheet 
* working with videos 

### Part 2:
This exercise extends EX 1 from the previous lab (scroll to see lab 5 below), which used the wordnik api to find a related word when the user enters a word. It has been modified to include various screens of navigation, animated shape objects, and it now takes in a phrase of words rather than a single word (finding a related word for each word in the phrase). 

** starter code **: p5.js > user input (with APIs) > EX 4

**Tasks**:
1. Run the starter code and click through to see test out the code
2. Animate the text on the instruction screen (line 96)
   * (The instruction screen contains text that tells the user the objective of the game.) 
   * Give this text an x and y position by defining two variables called xposition and yposition, and placing those where the x and y numbers go inside the text() call.  
   * Increment the xposition value until a given number is reached (hint: use a conditional statement found in [Program flow](https://p5js.org/learn/program-flow.html)lesson)
3. Add sound 
   * look for song files on the web. download one and upload to your Sketch Files by clicking Sketch Files > Upload File 
   * look at this [example](https://p5js.org/examples/sound-load-and-play-sound.html) that incorporates sound, pull from here 
   * make sure you play the song throughout the game 
4. Make the third screen appear more like a text-editor 
   * run the code from Path 1 EX 2 (Lab 5) to get an idea of a more editor-friendly user input 
   * hint: grab line 41 from p5.js > User Input > EX 2 > sketch.js and place it into the draw function for your current lab 
5. Edit Functionality 
   * give the player more than 10 seconds to enter a phrase (edit the time variable) 
   * add functionality to the 'FINISH' button on line 185
       * in the starter code, the FINISH button isn't mapped to a function. look at the button defined at line 76, and the mouse event that call's it's function on line 80. 
       * create a similar mousePressed line for the button that's on line 185
       * (above the nextScreen() function ), create a new function. give it any name. 
       * in this new function, use the clear() method to clear the canvas, then display whatever you like. this can be text, an image, shapes, a combination of these and more. 
       * make sure you link your 'FINISH' button to the function you just created 
   * Transform kathy's output by: 
       * [shuffling](https://p5js.org/reference/#/p5/shuffle), [reversing](https://p5js.org/reference/#/p5/reverse), [shortening](https://p5js.org/reference/#/p5/shorten), or altering her message in some way  
   * display the user's original message along with Kathy AI's message (hint: use the input.value() )

6. Get the definition for a given word using wordnik api :
   * Visit the [wordnik api page](https://developer.wordnik.com/docs#!/word/)  and click definitions 
   * Enter a word into the appropriate box, then click “try it out” 
   * You will be given a “request url”. Copy the last segment of the url (starting at **/definitions**) 
   * At the top of the sketch, define a new variable string called url3 and paste the url segment into the url3 variable 
   * Define another variable called definition
   * Inside the askWordnik function, copy and paste this line loadJSON(url1 + input.value() + url2, gotData); and replace **url2** with **url3** (so now you have a query that gets the definition instead of a related word) 
   * Do the same for the second JSON call in the askWordnik function
   * Inside the askWordnik function, change this line word = data[index1].words[index2]; by replacing word with the definition variable
   * In the draw function, add a line that displays the definitions you pulled with the API 

***
## Lab 1 (8/27/21): Getting Familiar with User Input
Walk through the following tutorials to practice how to grab user input, and use simple algorithms to process the text. Feel free to check out Path 2 if you're interested in peeking at APIs

### Part 1: Getting Started with the Editor and User Input
1. Navigate to the p5.js [Editor](https://editor.p5js.org/) 
2. The editor is composed to two components, the place where you edit the code for you sketch, and a window that shows you a preview of your sketch 
3. Click Sign Up to create an account (you won’t be able to save your project without an account
4. After creating an account, you’ll notice that you can now save and share your files. you can share your source code, a full screen version of your sketch, or embed your sketch in another webpage 
5. P5.js automatically names your project once it is saved for the first time. You’ll need to rename it by clicking the edit button beside the file name 
6. Click the Settings icon to change the theme for the editor, text size etc. 

**Your First Script (5-10 mins)**
Open the p5.js Editor here and work through the example on the [Getting Started](https://p5js.org/get-started/) page

***

### EX 1: Input from a text box + buttons

**resources**: [Getting text from a user - Text Input p5.js](https://www.youtube.com/watch?v=uNQSVU0IKec) 

**starter code**: This example gets text from user on button click and displays patterns of the  text on screen. In our class Github, navigate to  P5.js > User Input > EX 1  and copy the code from the sketch.js your p5.js editor. 

**tasks**:
 
1. Change it up:
* Alter the prompt to ask the user for their favorite animal 
* Inside the replicateText function, alter this line fill(random(255), 255, 255); to choose a random color for each r, g, b value 
* Try this: constrain the colors to be random shades of red 
* Use [createImg](https://p5js.org/reference/#/p5/createImg) to add a background image 
* At the top of sketch, define a new variable called paragraph 
* Create a [p element](https://p5js.org/reference/#/p5/createP) that contains a blurb about animals (i.e. animal extinction) 
* Display this in the same way the “greeting” variable is defined and displayed. Alter the x and y positions to place the p element text at the bottom of the window 
* Inside the replicateText function, generate 500 copies of the user input instead of 200 

2. Revamp the appearance 
* Create a background of four [nested images](https://p5js.org/examples/image-load-and-display-image.html)
* Fill in empty background spaces with two types of [primitive shapes](https://p5js.org/examples/form-shape-primitives.html) 
* can you make the shapes move? 

***

### EX 2: Input from a text box using keyboard press 
Ex 2 looks more like a text editor. Users can type as much text (within the defined window), then their text will be returned shuffled/out of order. 

**starter code**: Grab the code from  P5.js > User Input > EX 2 and copy the code from the sketch.js in your editor. 

**tasks**: 
1. Reverse the users input 
* At the top of the sketch, create a variable named reversedInput 
* Create a new function called reverseInput 
* Copy the code from the shuffleInput function, but replace the line that shuffles the text (the shuffle function call) with a line that [reverses](https://p5js.org/reference/#/p5/reverse) the the text
* In the keyPressed() function, create another condition that checks to see if the key == ‘r’ or ‘R’ (clicking r will signal reversing the users input)

***

### EX 3: User creates something artistic by typing letters
This exercise encourages you to modify this [keyboard code](https://p5js.org/examples/input-keyboard.html) from the p5 examples page 

**resources**: reference exercises 1 & 2 1 for code that gets text input from user

**tasks**: 
1. Alter the output 
* Map various keys to produce specific [primitive shapes](https://p5js.org/examples/form-shape-primitives.html)
* Edit the height of value for certain color strips to create a collage-like look of rectangular shapes 
* Print the user’s letters onto the screen as they type. Reference examples for getting user input in path 1 of this document  
* Give the letters an x and y position, and then (inside the draw function) increment this position in the x and y position to make the letters move 

### Part 2: Extending User Input
Walk through each of the following tutorials listed below. These examples will explain relevant concepts and how to integrate them into your projects. Please read through these pages thoroughly, and visit [https://p5js.org/learn/](https://p5js.org/learn/) to access other tutorials 

#### **[Coordinate System & Shapes](https://p5js.org/learn/coordinate-system-and-shapes.html)** 
This tutorial covers the basics of how the coordinate system works, the drawing of lines and shapes in relation to the coordinate system, and the various methods for aligning and manipulating the placement of objects within the grid.  

#### **[Program flow](https://p5js.org/learn/program-flow.html)**
This tutorial covers crucial topics that inform the understanding of using conditional logic along with the built-in functions in p5.js
* branching 
* loops 
* using the noLoop, loop(), and redraw() functions
* asynchronous events & interactive event listeners 
* loading JSON & APIs
* useful built-in callback functions 

#### **[Interactivity](https://p5js.org/learn/interactivity.html)**
This tutorial covers these concepts in depth:
* using and manipulating mouse data
* working with mouse buttons
* using keyboard data, + key codes and keyboard data specifics
* handling mouse & keyboard events 
* handling event flow & manipulating the cursor 

#### **[Beyond the canvas](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)**
This tutorials covers the following concepts: 
* pointers and methods 
* creating dynamic html elements 
* creating HTML images & HTML media elements 
* element-specific event listeners 
* setting styling properties for elements 
* using a CSS stylesheet 
* working with videos 

This exercise extends the keyboard exercise from EX 3 above. Elements of interactivity, program flow, and displaying objects beyond the canvas are now included in this extended example. 

**starter code**: P5.js > User Input > EX 4

**Tasks**:
1. Run the starter code and click through to see what the example does 
2. Animate the text on the instruction screen (line 96)
   * (The instruction screen contains text that tells the user the objective of the game.) 
   * Give this text an x and y position by defining two variables called xposition and yposition, and placing those where the x and y numbers go inside the text() call.  
   * Increment the xposition value until a given number is reached (hint: use a conditional statement found in [Program flow](https://p5js.org/learn/program-flow.html)lesson)
3. Add sound 
   * look for song files on the web. download one and upload to your Sketch Files by clicking Sketch Files > Upload File 
   * look at this [example](https://p5js.org/examples/sound-load-and-play-sound.html) that incorporates sound, pull from here 
   * make sure you play the song throughout the game 
4. Edit Functionality 
   * give the player more than 10 seconds to type in a word (edit the time variable) 
   * allow the user to enter other punctuation marks (the starter code only accounts for spaces and periods)
       * hint: look up the [key code](http://keycode.info/) for exclamation points, questions marks etc. and add another condition that checks for these (see the keyPressed() function on line 225, this has been done for space bar and periods
   * add functionality to the 'SEND' button on line 121 
       * in the starter code, the SEND button isn't mapped to a callback function. look at the button defined at line 54, and the mouse event that call's it's function on line 60. 
       * create a similar mousePressed line for the button that's on line 121
       * on line 129 (above the nextScreen() callback function for our other buttons), create a new function. give it any name. 
       * in this new function, use the clear() method to clear the canvas, then display whatever you like. this can be text, an image, shapes, a combination of these and more. 
       * make sure you link your 'SEND' button to the function you just created 
   * Allow the user to use the backspace button to delete a character 
       * hint: this involves using the [BACKSPACE](https://p5js.org/reference/#/p5/keyPressed) key code to create another condition inside the keyPressed() 225 function on line for backspace 
       * then, inside this condition use the [array.pop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/pop) method on the letters array to remove the last element from the array 
       * look at the keyPressed() function to understand how the letters array is being used 
   * display the user's original message (letters array) on the final screen with the translated message (hint: create a new line after line 125, loop through the letters array and display it's contents as a text() element 
