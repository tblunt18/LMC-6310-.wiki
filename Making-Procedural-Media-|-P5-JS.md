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
* [Giphy API](https://api.giphy.com/) for pulling images from giphy’s database into your project.. [Tutorial](https://www.youtube.com/watch?v=mj8_w11MvH8&list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r&index=10)
* [NYTimes](https://developer.nytimes.com/get-started) allows you to access articles from the web...[Tutorial](https://www.youtube.com/watch?v=IMne3LY4bks&list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r&index=9)
* [Wikipedia API](https://www.youtube.com/redirect?q=https%3A%2F%2Fwww.mediawiki.org%2Fwiki%2FAPI%3AMain_page&redir_token=QUFFLUhqbXZzVmZibUdlRFpNWEVSYWoyZVVfemNMRzR5UXxBQ3Jtc0tsaEVZMUp0WS1PYkNwUkFkcUVpeERHN0FuZzdOUXlheGRkNmY2VTVsV3hTYjFjZ0FCQmdNUVVoeGhIbmN4a3VnbGRKUGJOelFSYTVNcUJCMEFVQVFSQy1OZnVpTzdKQXd3Y0M1bWFEV0oxYmNXOHhubw%3D%3D&event=video_description&v=RPz75gcHj18) for crawling random topics on wikipedia...[Tutorial](https://www.youtube.com/redirect?q=https%3A%2F%2Fwww.mediawiki.org%2Fwiki%2FAPI%3AMain_page&redir_token=QUFFLUhqbXZzVmZibUdlRFpNWEVSYWoyZVVfemNMRzR5UXxBQ3Jtc0tsaEVZMUp0WS1PYkNwUkFkcUVpeERHN0FuZzdOUXlheGRkNmY2VTVsV3hTYjFjZ0FCQmdNUVVoeGhIbmN4a3VnbGRKUGJOelFSYTVNcUJCMEFVQVFSQy1OZnVpTzdKQXd3Y0M1bWFEV0oxYmNXOHhubw%3D%3D&event=video_description&v=RPz75gcHj18)
* [Wordnik API](https://developer.wordnik.com/#signUpForm) for pulling words, definitions, likewords etc...[Tutorial](https://www.youtube.com/watch?v=YsgdUaOrFnQ&list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r&index=8) 
* [Metaweather API](https://p5js.org/examples/hello-p5-weather.html) gives you access to the weather….[Tutorial](https://p5js.org/examples/hello-p5-weather.html)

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

INTERACTIVE EXAMPLES 

Remember, completion of this project requires a user's input. Applying a generative model that you find on the web is great, but you'll need to think about how a user input might map onto certain parts of whichever model you choose. 

[Panoramical](http://www.panoramic.al/) is an interactive game that allows users to engage with the audio and visuals of the game through multiple inputs. It is a really complex example, but still gives us inspiration on user input possibilities. See this [video](https://www.youtube.com/watch?v=ym5ybqkCVX8) describing the gameplay. 

![](http://kevinw.github.io/pano/vid/grow1.mp4)


### Step 2: Exploring New Logics
play with logics that impact things