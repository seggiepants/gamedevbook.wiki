I want to make a game development book. I do want it to be something that a teen can start coding with. I also want them to be able to use it, on a computer they don't have admin access to (so no install required). Ideally it should work on a Chromebook assuming schools still use those. It should take them through the basics of programming up through making a handful of games starting with text based and moving up to 2D and maybe 3D. Finally deploying it to the web (maybe through [itch.io](https://itch.io/)) to share with their friends.

That makes things tricky. I think [replit](https://replit.com/) went all-in on AI, and [glitch](https://blog.glitch.com/) died. So they are no-longer a good idea. [CodePen.io](https://codepen.io) would probably work. However, I think I might want to try [P5.js](https://p5js.org/). The [Coding Train](https://thecodingtrain.com/) on [youtube](https://www.youtube.com/c/TheCodingTrain/videos) uses it and makes it look capable. There is also the [p5.js Web Editor](https://editor.p5js.org/) which would allow people to code without installing anything and show off their creations to their friends with a link. It is also a little more game-centered than codepen.io. If I do use p5.js I will need to rethink the beginning of the book as I won't have a console.

I also want to try writing the book with [reStructuredText](https://en.wikipedia.org/wiki/ReStructuredText) and/or [Markdown](https://en.wikipedia.org/wiki/Markdown) using [Sphinx](https://www.sphinx-doc.org/en/master/), or [jupyter book](https://jupyterbook.org/). I might try jupyter book first since I quite like [Jupyter Notebook](https://jupyter.org/). This should make it more git-friendly. I might be able to make it automatically build the book when I check things in if I set things up just right.

### Chapter Ideas
* Introduction to HTML (maybe a bit of CSS too).

  * Hello World in HTML
  * Choose your own adventure
  * Tags HTML, HEAD, BODY, P, B, I (use CSS for B, I), DIV, SPAN, A, etc.
  * Class and ID
  * Link in Javascript and CSS 
* Introduction to JavaScript

  * Hello World in Javascript (Console vs Add a Element)
  * Math Operations + - * / % type conversion
  * Number bases Binary, Decimal, Hexidecimal (color codes)
  * Boolean operations AND, OR, NOT, (XOR?) (Bitwise)
  * Data Types numbers integer/floating point, strings, booleans
  * Variables
  * IF statements
  * For, For of, .forEach, While, Do .. While
  * Functions
    * Fahrenheit to/from Celsius
    * Recursion
  * JSON objects
  * Lambda Functions
  * Promises
  * Require vs Import
  * Higher order functions
  * liveServer (run a local server - maybe repeat some examples in p5.js)(CORS)
  * getElementById/getElementByClass
  * createElement/removeChild
  * input text/button/list, etc.
  * Alert/Confirm/Prompt
  * 
* Introduction to P5.js

  * Setup an account
  * Hello World in P5.js
  * Lines/Bubbles
  * Uploading files to editor then loading from javascript.
  * Images
  * Audio

### Other Topics
* Fractals/Simulation

  * Game of Life
  * Sierpenski Triangle
  * Dragon Curve
  * L-Systems
  * Mandelbrot
  * Julia
  * Koch Snowflake
* Computing Topics

  * Binary Tree (for BSP tree or maybe quad tree) or generating a random dungeon in a roguelike
  * Recursion
  * Sorting (draw back to front)
  * Shaders?
  * Simulation/Physics
  * Maze Generation
  * A* search (path finding)

* Game topics

  * Sprite, Sprite Animation
  * Tile Map
  * Audio SFX/Music [jsfxr](https://sfxr.me/)
  * 3D Models?
  * Circle-Circle or Axis Aligned Bounding Box collision
  * Picking (choose a unit)
  * Walkable areas (triangle intersection, waypoints)

### Game Ideas
I probably can only do a few of these.
* Guess the number
* Hangman
* Gorillas.bas, Worms, Artillery (physics)
* Snake
* Combat!
* Maze man / Pac Man
* Small text adventure
  * Data driven load json object(s) from file with room information
* Upgrade small text adventure with a GUI, inventory window (with drag/drop), and pictures
* Upgrade again until we have something [Day of the Tentacle](https://en.wikipedia.org/wiki/Day_of_the_Tentacle)-ish
  * Walk to, queueing commands.
* Side branch and make it use a overhead/side view with a tile map.
* Upgrade the side branch to have something zelda/pokemon-ish
* Side branch the side branch to make a 2d platformer (Single screen like Tumble Pop/Bubble Bobble or Scrolling like Mario/Sonic)
* Tic-Tac-Toe/Checkers with Alpha Beta Pruning 
* Tetris/Columns (probably columns -- what about puyo pop)
* Space Invaders
* Upgrade to Galaga
* Upgrade to Raiden/Gradius
* Roguelike
* Breakout/Pong/Arkanoid
* With [Speech Synthesis](https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis) working I could make a Berzerk clone (Robo-Cat Dungeon).
* 3D - Racing Game or Flight Simulator (afterburner or outrun)
* Raycaster (mix with 3D textured polygons maybe) Doom/Wolfenstein

Ideally I would like to port the book to several languages such as JavaScript/TypeScript, Python, C#, C++ (maybe with SDL), Lua using Love2D (maybe). If I did that, this would end up more a Rosetta stone of wimpy game programming, so that might be a bit silly.

I pre-wrote some sample programs in Javascript and Fuze years ago, they may or may not be used.
* Hello World: Default first program
* Number Guess: Guess the number and a sort of reference card.
* Word Jumble: Unscramble a word. (Decided on this instead of Hangman, everyone does Hangman).
* Hangman: I still made Hangman anyway. The JavaScript version is rather nice.
* Silly Story: Mad-libs style word replacing nonsense story generator.
* Monty Hall: Plant in the idea of simulation with a computer.

TO DO:
Start writing the book part, not just the sample programs.