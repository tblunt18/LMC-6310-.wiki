# Basics
P5.js is a JavaScript library for creative coding. Using the metaphor of a sketch, p5.js has a full set of drawing functionality. However, you’re not limited to your drawing canvas. You can think of your whole browser page as your sketch, including HTML5 objects for text, input, video, webcam, and sound.
### Getting Started 
* The easiest way to start using p5.js is to set up a new project using this [Editor](https://editor.p5js.org/) 
* You can also use p5.js with editors like Sublime Text, Brackets, and Atom. [Learn more](https://p5js.org/get-started/#settingUp) 
* Projects created using the web editor can be saved and uploaded 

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

### Anything Daniel Shiffman 
Daniel's youtube series on p5.js is extremely informative and covers a variety of introductory and advanced topics. You can start here: 
https://www.youtube.com/watch?v=HerCR8bw_GE&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA 
Or do coding challenges if you're more advanced:
https://www.youtube.com/watch?v=17WoOqgXsRM&list=PLRqwX-V7Uu6ZiZxtDDRCi6uhfTH4FilpH

# APIs
Here's a list of APIs to explore as you create your projects 
_image based_

* [Giphy API](https://api.giphy.com/) for pulling images from giphy’s database into your project.. [Tutorial](https://www.youtube.com/watch?v=mj8_w11MvH8&list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r&index=10)
* [Chromata API](https://www.michaelbromley.co.uk/experiments/chromata/#about)
* [Metaweather API](https://p5js.org/examples/hello-p5-weather.html) gives you access to the weather….[Tutorial](https://p5js.org/examples/hello-p5-weather.html)

_text based_

* [NYTimes](https://developer.nytimes.com/get-started) allows you to access articles from the web...[Tutorial](https://www.youtube.com/watch?v=IMne3LY4bks&list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r&index=9)
* [Wikipedia API](https://www.youtube.com/redirect?q=https%3A%2F%2Fwww.mediawiki.org%2Fwiki%2FAPI%3AMain_page&redir_token=QUFFLUhqbXZzVmZibUdlRFpNWEVSYWoyZVVfemNMRzR5UXxBQ3Jtc0tsaEVZMUp0WS1PYkNwUkFkcUVpeERHN0FuZzdOUXlheGRkNmY2VTVsV3hTYjFjZ0FCQmdNUVVoeGhIbmN4a3VnbGRKUGJOelFSYTVNcUJCMEFVQVFSQy1OZnVpTzdKQXd3Y0M1bWFEV0oxYmNXOHhubw%3D%3D&event=video_description&v=RPz75gcHj18) for crawling random topics on wikipedia...[Tutorial](https://www.youtube.com/redirect?q=https%3A%2F%2Fwww.mediawiki.org%2Fwiki%2FAPI%3AMain_page&redir_token=QUFFLUhqbXZzVmZibUdlRFpNWEVSYWoyZVVfemNMRzR5UXxBQ3Jtc0tsaEVZMUp0WS1PYkNwUkFkcUVpeERHN0FuZzdOUXlheGRkNmY2VTVsV3hTYjFjZ0FCQmdNUVVoeGhIbmN4a3VnbGRKUGJOelFSYTVNcUJCMEFVQVFSQy1OZnVpTzdKQXd3Y0M1bWFEV0oxYmNXOHhubw%3D%3D&event=video_description&v=RPz75gcHj18)
* [Wordnik API](https://developer.wordnik.com/#signUpForm) for pulling words, definitions, likewords etc...[Tutorial](https://www.youtube.com/watch?v=YsgdUaOrFnQ&list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r&index=8) 

***
## Lab 7 (10/7/21): Bringing to Life Through Sound
In this lab, we'll be playing with sound for a different take on the theme of bringing images to life. Project 2 requires that we take an image from the High Museum to bring to life through some procedural process. We can extend the experience of this by engaging sound in two ways: 1) playing pre-recorded sounds at various points in the procedural process (simple) and 2) using sound as an input to drive procedural (complex) processes. Today we'll look at both in the following exercises. 

### Mini Exercise 1: Kittens

Navigate to the [starter code](https://editor.p5js.org/keriab/sketches/6L47oZkE-) to begin the exercise. You'll find a sketch that displays a small gallery of images. Next: 

1. On line 16 create a variable called meow
2. Inside of the preload() function, [load the sound](https://p5js.org/reference/#/p5/loadSound) into meow (the mp3 file is already in the project files)
3. Challenge: figure out how to only play the meow sound when the kitten image is selected in the gallery (hint: you'll need to know the image index in the imagesArray) 

### Mini Exercise 2: Extending Sound Input 

Now let's change a visual output based on how loud our kitten meows. 

1. Create a variable called mic below the meow variable 
2. In setup(), create and start an audio input ([example](https://p5js.org/examples/sound-mic-input.html)). These commands allow p5.js to access your device's internal microphone 
3. In draw(), create a variable called volume and store the microphone's level ([example](https://p5js.org/examples/sound-mic-input.html)). _Note_ that microphone levels range from 0 - 1. You can log the volume variable to the console to get a sense of how the values map to the volume of your voice. 
4. In draw(), create a condition that checks to see whether the volume is greater than 0.5 . Choose what you'd like the program to do if the condition is true (must be visually visible).

### Mini Exercise 3: Updating Pixels from Sound Input 

**Challenge:** Using the same logic from Exercise 2, update the kitten image pixels with a color found in the image when the volume variable reaches a certain number (remember that it must be between 0 and 1). 

You could create a function called changePixels() that borrows the logic from [this example](https://compform.net/pixels/) to be called whenever the desired volume is reached. You would need to pass in the kitten image from the imagesArray 

example contents of changePixels()
img.loadPixels();

for (var y = 0; y < img.height; y++) {
    for (var x = 0; x < img.width; x++) {
        var c = color(random(255), random(255), random(255));
        img.set(x, y, c);
    }
}

img.updatePixels();

***
## Lab 6 (10/1/21): Mapping Generative/Procedural Processes onto Images
Project 2 on Making Procedural Media is still a P5 project. You pick any piece that is currently in the High Museum of Atlanta (installations, paintings, vases, texts), and then think about what would happen if the piece came to life overnight at the museum. You will be bringing the piece to life by applying a procedural code onto the art piece of your choosing to activate it and make it move. This project should have an input that impacts the art piece and an output (which is the procedurally altered museum piece). For example, one may use sound as an input, where louder sounds generate a certain effect on the image. 

### Step 1: Thinking about Procedurality and Generative Art
To get in the mind of thinking about mapping movement onto installations, lets first look for inspiration on the themes of generative art and bringing things to life. Spend about 20-30 minutes looking at what some projects present as generative/procedural art. Consider how the pieces move. Does the content on screen grow or pulse? is it moving organically? blinking? What is happening in the canvas over time? 

The [projects at Nervous](https://n-e-r-v-o-u-s.com/projects/) take on generative art through procedurally creating connections with nature. The [zoetropes](https://n-e-r-v-o-u-s.com/projects/sets/zoetropes/) project in particular nods to the procedural media assignment of bringing things "to life" in a different way. Visit their site for more examples.

![](https://n-e-r-v-o-u-s.com/projects/i.php?/000/828/florescence1,270.180.80.60.crop.1425752739.gif) ![](https://n-e-r-v-o-u-s.com/projects/i.php?/000/831/hyphaeZoetrope2,270.180.80.60.crop.1425752913.gif)

Nervous also show us the concept of creating [generative geode puzzles](https://n-e-r-v-o-u-s.com/projects/albums/geode-puzzle/), often starting with blank canvas to generate shapes. 

![](https://n-e-r-v-o-u-s.com/projects/i.php?/001/283/orbicularGeode-back,medium.crop.1542398938.jpg) ![](https://n-e-r-v-o-u-s.com/projects/i.php?/001/282/maze,medium.crop.1542398921.gif) 

![](https://n-e-r-v-o-u-s.com/projects/i.php?/001/268/diagram-geodeGrow4,medium.crop.1542398276.png)

Notice how they apply a certain logic to an algorithm based on the body (i.e. modeling a function of the nervous system). In some examples, this is logic of taking individual "seeds" and programming them to spread until each of them reach a certain size helps to frame what occurs programmatically. For Nervous, models of the body and nervous system drive all of their generative work. What models are you interested in exploring? 

-----------

Jared Tarbell's "[gallery of computation](http://www.complexification.net/gallery/)" takes us through a variety of procedural projects inspired by nature, infrastructures, and other concepts. Tarbell writes: "The following images use tornado photography as a color substrate and approximately 2200 individually fitted boxes. The structure of the fitted box region is determined randomly using the order in which boxes appear. Those boxes that appear earlier have a greater chance of a larger size.". The [box fitting algorithm](http://www.complexification.net/gallery/machines/boxFitting/) is discussed further if you're inspired to use it.

![](http://www.complexification.net/timeline/WTsubstrate.jpg) ![](http://www.complexification.net/gallery/machines/boxFittingImg/boxA0014.jpg)

----------

Anders Hoff's [projects](https://inconvergent.net/generative/) are inspired by both biological and artistic representations to produce or alter art. An example is seen in Hoffs [digital remake](https://inconvergent.net/generative/linetrace/) of [John Frazen's](http://www.johnfranzen.com/each-line-one-breath.html) linework art. They note, "Essentially Franzen draws lines where each line traces the outline of the previously drawn line. As each hand drawn line will have slight variations, interesting patterns soon emerge."

![](https://inconvergent.net/img/generative/linetrace1.jpg)

In conceptualizing the algorithm's design that mimics Franzen's linework, Hoff notes "Drawing shapes on the computer is fairly straight forward. A line consists of a number of vertices (points) with an edge (segment) between them...drawing these lines the same way that Franzen does can be done by drawing curvy shapes with many vertices in them. The tracing behaviour is a bit more tricky, but there are a number of ways you can try." **Hoff keeps all projects listed in the gallery in a [GitHub repository](https://github.com/inconvergent?tab=repositories) that may be good to reference in this project**. 

![](https://inconvergent.net/img/generative/differential-mesh3-tri.gif) ![](https://inconvergent.net/img/generative/sand-spline.gif)

----------

**INTERACTIVE EXAMPLES** 

Remember, completion of this project requires a user's input. Applying a generative model that you find on the web is great, but you'll need to think about how a user input might map onto certain parts of whichever model you choose. 

[Panoramical](http://www.panoramic.al/) is an interactive game that allows users to engage with the audio and visuals of the game through multiple inputs. It is a really complex example, but still gives us inspiration on user input possibilities. See this [video](https://www.youtube.com/watch?v=ym5ybqkCVX8) describing the gameplay. Think about the types of input described in the gameplay video. 

![](http://kevinw.github.io/pano/img/media/PANORAMICAL_2015-08-20_16-01-49.gif) ![](http://kevinw.github.io/pano/img/media/PANORAMICAL_2015-08-20_15-57-26.gif) 

-----------

The Chromata generative art tool by [Michael Bromley](https://www.michaelbromley.co.uk/project/) is "a small tool written in JavaScript which can turn any image into a unique, animated artwork. Written in ES6 JavaScript, using canvas and canvas blends...Path finders are seeded on a canvas and independently trace their own path through the image, reading the colour data of each pixel and altering their course based on a set of configurable rules." [DEMO](https://www.michaelbromley.co.uk/experiments/chromata/)

![](https://www.michaelbromley.co.uk/media/2015/03/chromata.jpg)

Bromley provides a breakdown of the code and a [quick start guide](https://www.michaelbromley.co.uk/experiments/chromata/) to running the Chromata script and using the Chromata API if you're interested! 

--------

The Weavesilk game made by Yuri Vishnevsky allows users to draw on a canvas that applies a procedural logic to creating mirrored images of what is drawn. See [DEMO](http://weavesilk.com/)

![](https://image.yaksgames.com/v2/game/6/3/3/SFDoF9MZ2jbzZNxW9Lq8NnBJ3Tr07rutoZXlM6qv.jpeg?w=240) ![](https://image.yaksgames.com/v2/game/7/9/3/wmVlOEgec3tzucN0EaRdydUURYcY83vayN07nhOq.png?w=240)

In weavesilk, **user input** is also extended through "Blue Dot Controls" where "seven colors available (red, orange, yellow, green, blue, purple, and light gray)" are offered. These controls allow users to change the colors of lines as they drag the mouse, blending together multiple colors. User input is further described on the weavesilk site: "You can control the symmetry of your design - It offers several options (No Rotational symmetry, 2-fold, 3-fold, 4-fold, 5-fold, 6-fold rotational symmetry). You can turn the "mirror across center" and "spiral towards center" on or off."

Which controls or options will the user have when interacting with your procedural media? Will there be one or several input options? Do users get to determine the final output (i.e. rotation of images, colors etc)

---------

There are thousands of projects on the [Open Processing](https://openprocessing.org/browse/#) site to pull inspiration from for this project and the next project on Making Performative Media. These projects show us how others are playing with concepts of movement, displacement, humanization and more. A simple example of humanization with simple mouse input can be found in [Che-Yu Wu's](https://openprocessing.org/user/139364?view=sketches&o=168) Open Processing Project titled [Strange Robots](https://openprocessing.org/sketch/1150492). As the mouse moves across the screen, the facial expressions of robots shift. 

![](https://openprocessing-usercontent.s3.amazonaws.com/thumbnails/visualThumbnail1244022@2x.jpg?hash=20210813001434) ![](https://openprocessing-usercontent.s3.amazonaws.com/thumbnails/visualThumbnail1250085@2x.jpg?hash=20210902092333)

The [Misunderstood sketch](https://openprocessing.org/sketch/1250085) created by [Vamos](https://openprocessing.org/user/65884?view=sketches&o=108) starts with a distorted image with displaced pixels. The user then interacts with several different sliders to further shift or attempt to restore the image. 

----------

### Step 2: Design Activity 
Before we begin to program anything, let's take some time to think through how a piece from the High Museum would come to life at a high level. Recall the different biological, natural, and artistic representations of systems that we've seen today. Then using [Canva](https://www.canva.com):

1. start with a picture of an exhibit from the High Museum. try to find a piece that provides enough content to start with (it can still be a very simple exhibit)

2. study the image. what within that image can be brought "to life" through movement, humanization or stylizing, or some biological transformation? identify several of these instances in the piece you choose. 

3. begin to create what you imagine to be a live image of the exhibit. think through how a user's input would change or add to the image that you're constructing. Canva allows you to create multiple pages for the same design so you can show steps for how your image shifts or changes over time/through interaction.

_Here's my own example:_ 

I found this exhibition on the High's website, it's on women photographers. Starting with an image of Zanele Muholi shown in the exhibition, I thought that it would be interesting to watch Zanele's hair come to life by taking some sort of procedural pattern or logic that mimics growth. For user input, the mouse movement would spread Zanele's hair in directions that follow the mouse. 

<img src="https://high.org/wp-content/uploads/2020/09/2017.300-Muholi_o4.jpg" alt="alt text" width="500px" height="500">

<img src="https://media.giphy.com/media/tPxNV2nc4YsZRKQjMR/giphy.gif" width="360" height="480">


### Next Lab (7): User-Altered Images Using the [Chromata API](https://www.michaelbromley.co.uk/experiments/chromata/#about) 
While you're thinking through possible systems, inputs, and outcomes that you would like to engage in your work, know that we'll be further exploring the Chromata API. This exercise walks us through 1) locating a procedural code and applying it to this project, and 2) adding options for user input to control the procedural code we choose. Starter-code will be available at the start of the next lab. 