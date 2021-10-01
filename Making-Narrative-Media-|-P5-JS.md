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
