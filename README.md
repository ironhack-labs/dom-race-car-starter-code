![logo_ironhack_blue 7](https://user-images.githubusercontent.com/23629340/40541063-a07a0a8a-601a-11e8-91b5-2f13e4e6b441.png)

# DOM Race Car | Code-along


![Island Racer Logo](images/logo.png)

<details>
  <summary>
   <h2>Learning Goals</h2>
  </summary>
  Upon completion of this code-along, you will be able to:

- Create a simple 2d game using HTML, CSS, JavaScript, and DOM.
- Implement game logic and UI, including start screen, game screen, and game over screen.
- Use classes to create the elements of the game (the player and the obstacles).
- Use `setInterval()` to create a game loop that continuously updates the game elements.
- Handle user input with keyboard events to control the player.
- Create randomly positioned obstacles and remove them when they are no longer needed.
- Detect collisions between elements of the game.
- Create, style, move and remove elements in the DOM.

  <br>

  <hr>

</details>

## Introduction

We are ready to start making 2d games using the knowledge we have gained so far in HTML, CSS, and JavaScript. In this code-along, we will create a **Race Car** game using DOM manipulation and classes.

The goal of this code-along is to help you practice for the Module 1 project.

We will build the game **together**, step by step. Code along with the teacher, ask questions as we go, and don't worry if you get errors: we will read them and fix them together.

### What we will build

By the end of this code-along, the game will look like this: the road moves, red cars come down the road, the player moves the blue car left and right to avoid them, and the game is over when the player crashes.

<img src="https://education-team-2020.s3.eu-west-1.amazonaws.com/web-dev/m1/lab-dom-race-car/lab-dom-race-car-start-game-obstacles.gif" width="600" style="display: block; margin: 0 auto" />

<br>

## Requirements

- Fork this repo
- Clone this repo

<br>

## Instructions

### Iteration 0: Getting Started

The first thing we will do is get familiar with the starter code:

1. Open the `index.html` file and take a look at the HTML structure of the game. The game has three screens:

   - `#start-screen` - the screen with the **Start Game** button. It is the only screen visible when the page loads.
   - `#game-screen` - the screen we see while playing. It contains the stats (score and lives) and the `#game-box`, which is the box (the road) where the cars will be added.
   - `#game-over-screen` - the screen shown when the game is over.

   At the bottom of the file, notice the `defer` attribute in the script tag:

   ```html
   <script src="./js/main.js" defer></script>
   ```

   `defer` tells the browser to **wait until all the HTML has been loaded** before running the script. This way, when our JavaScript uses `document.querySelector()`, the elements already exist on the page.

2. Open the `styles/style.css` file and take a look at the CSS styles for the game. The styles are already provided, but you are free to change them to your liking.

3. Open the `js/main.js` file. It only has comments that divide the file into four sections. We will write the main logic of the game in this file, keeping each piece of code in its section:

   ```js
   //* GLOBAL DOM ELEMENTS

   //* GLOBAL GAME VARIABLES

   //* GLOBAL GAME FUNCTIONS

   //* EVENT LISTENERS
   ```

<br>

The start screen is already displayed on the page, as shown below.

![island racer game start screen](https://education-team-2020.s3.eu-west-1.amazonaws.com/web-dev/m1/lab-dom-race-car/lab-dom-race-car-start-screen.png)

Upon clicking the **Start Game** button, the player should transition from the _start screen_ to the _game screen_, starting the game.

<br>

## Iteration 1: Create the Game

In this iteration, we will create the global variables of the game in the `js/main.js` file.

Since these variables are created at the top level of the file (not inside a function), they are **global**: we can use them in any function of `main.js`, in the other JS files we will create later, and even in the DevTools console, which is very useful for debugging.

### Global DOM elements

First, let's select the elements of the DOM we will need. Add them under the `//* GLOBAL DOM ELEMENTS` comment:

```js
//* GLOBAL DOM ELEMENTS

// screens
const startScreenElement = document.querySelector("#start-screen");
const gameScreenElement = document.querySelector("#game-screen");
const gameOverScreenElement = document.querySelector("#game-over-screen");

// game box (the road)
const gameBoxElement = document.querySelector("#game-box");

// buttons
const startBtnElement = document.querySelector("#start-button");
```

> We add `Element` at the end of the variable names that hold DOM elements. This way, it is easy to tell which variables are DOM elements and which ones are not. We will use the same name, `element`, for the DOM element inside our classes.

<br>

### Global game variables

Next, let's create the variables that will hold the data of the game. Add them under the `//* GLOBAL GAME VARIABLES` comment:

```js
//* GLOBAL GAME VARIABLES

let playerObj = null;
let obstaclesArr = [];

let gameIntervalId = null;
let obstacleIntervalId = null;
```

- `playerObj` - will hold the player object. It is `null` until the game starts.
- `obstaclesArr` - will hold all the obstacle objects that are on the road.
- `gameIntervalId` - will hold the id of the interval running the game loop. We need it to stop the game loop when the game is over.
- `obstacleIntervalId` - will hold the id of the interval that adds new obstacles. We also need to stop it when the game is over.

We use `let` because all these variables will change during the game.

<br>

## Iteration 2: Start the Game

Now let's make the **Start Game** button work. When the game starts, we want to:

1. Hide the start screen and show the game screen.
2. Start the **game loop**: a function that runs about 60 times per second and updates everything that happens in the game.

Add these two functions under the `//* GLOBAL GAME FUNCTIONS` comment:

```js
//* GLOBAL GAME FUNCTIONS

function gameStart() {
  // 1. change the screens
  startScreenElement.style.display = "none";
  gameScreenElement.style.display = "flex";

  // 2. start the game loop (about 60 times per second)
  gameIntervalId = setInterval(gameLoop, Math.round(1000 / 60));
}

function gameLoop() {
  console.log("game loop running");
}
```

`1000 / 60` is about 17 milliseconds. Running the game loop every 17ms means it runs about 60 times per second, which is the same as 60 frames per second (60fps).

Then add the event listener for the start button under the `//* EVENT LISTENERS` comment:

```js
//* EVENT LISTENERS

startBtnElement.addEventListener("click", gameStart);
```

Click the **Start Game** button and open the DevTools console: you should see the message `game loop running` appearing again and again. Once you see it working, remove the `console.log()`, as it will fill the console very quickly.

 <img src="https://education-team-2020.s3.eu-west-1.amazonaws.com/web-dev/m1/lab-dom-race-car/lab-dom-race-car-start-game.gif" width="600" style="display: block; margin: 0 auto" />

<br>

> **How does the road move?** The road is not moved with JavaScript, it is a **CSS animation**. Check the `#game-box` styles in `style.css`: the line `animation: slide 4s linear infinite;` runs an animation called `slide` that lasts 4 seconds and repeats forever. The `slide` animation is defined with `@keyframes`: it says where the road image should be at the start (`from`) and at the end (`to`) of the animation, and the browser fills in all the steps in between. The image moves down by exactly its own height (`800px`), so when the animation starts again, the road looks the same and we never notice the jump.
>
> We won't go deeper into animations today. After class, read [Using CSS animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations/Using_CSS_animations) and [@keyframes](https://developer.mozilla.org/en-US/docs/Web/CSS/@keyframes) on MDN.

<br>

## Iteration 3: Create the Player

In this iteration, we will create the `Player` class, which represents the player's car.

### Create the file

1. In the `js/` folder, create a new file called `player.js`.

2. In the `index.html` file, add a script tag to link the `player.js` file. Add it **before** the `main.js` script tag, also with `defer`:

   ```html
   <script src="./js/player.js" defer></script>
   <script src="./js/main.js" defer></script>
   ```

   Scripts with `defer` run in the same order they appear in the HTML. By adding our classes first, they are ready before `main.js` uses them.

<br>

### Create the Player class

The `Player` class will have the following properties:

- `element` - the DOM element (an image) that represents the player on the screen. We create it and add it to the `gameBoxElement` as soon as the player object is created.
- `x` and `y` - the position of the player inside the game box, in px. `x` is the distance from the left side and `y` is the distance from the top.
- `width` and `height` - the size of the player, in px.
- `speed` - how many px the player moves each time a key is pressed.

And one method:

- `updatePosition()` - updates the `left` and `top` styles of the `element` with the current `x` and `y` values. In other words, it makes the DOM show what the object says.

Inside `player.js`, add the following code:

```js
class Player {
  constructor() {
    // create the DOM element and add it to the game box
    this.element = document.createElement("img");
    this.element.src = "./images/car.png";
    gameBoxElement.append(this.element);

    // position and size (in px)
    this.x = 210;
    this.y = 420;
    this.width = 80;
    this.height = 160;

    // how many px the player moves each time a key is pressed
    this.speed = 20;

    // initial styles
    this.element.style.position = "absolute";
    this.element.style.width = `${this.width}px`;
    this.element.style.height = `${this.height}px`;

    // place the element in its initial position
    this.updatePosition();
  }

  updatePosition() {
    this.element.style.left = `${this.x}px`;
    this.element.style.top = `${this.y}px`;
  }
}
```

A few things to notice:

- We don't pass any arguments to the constructor. All the initial values of the player are always the same, so the class decides them by itself.
- We can use `gameBoxElement` inside the class because it is a global variable created in `main.js`.
- The element is positioned `absolute`, so we can place it exactly where we want using `left` and `top`. This works because `#game-box` has `position: relative` in the CSS.
- We call `this.updatePosition()` at the end of the constructor to place the player in its initial position. After that, we will **only** call it when the player moves. There is no need to update the player in the game loop 60 times per second if it hasn't moved.

> **Key idea: first we change the data, then we update the DOM to match it.** The position of the player lives in the object (`x` and `y`). The DOM element only **shows** that position, through `updatePosition()`. We will never read the position from the DOM: when something changes, we change the data in JavaScript and then update the DOM. You will use this same idea in the rest of the game, and later in React.

> **Not every element of a game needs an image.** For simple shapes, like squares or circles, you can create a `div` instead and give it a color with CSS. For example:
>
> ```js
> this.element = document.createElement("div");
> this.element.style.backgroundColor = "blue";
> this.element.style.borderRadius = "50%"; // makes it round
> ```
>
> This is also a great way to start a game quickly and add the images later.

<br>

## Iteration 4: Add the Player to the Game

### Create the player when the game starts

Now let's create the player when the game starts. In the `gameStart()` function of `main.js`, create a new `Player` object and store it in the `playerObj` global variable:

```js
function gameStart() {
  // 1. change the screens
  startScreenElement.style.display = "none";
  gameScreenElement.style.display = "flex";

  // 2. add the initial elements of the game
  playerObj = new Player(); // added

  // 3. start the game loop (about 60 times per second)
  gameIntervalId = setInterval(gameLoop, Math.round(1000 / 60));
}
```

Click **Start Game**. You should see the player's car on the road.

![island racer game - player car showing](https://education-team-2020.s3.eu-west-1.amazonaws.com/web-dev/m1/lab-dom-race-car/lab-dom-race-car-player.png)

<br>

### Add the movement methods

Next, let's add two methods to the `Player` class to move the car left and right. Each method:

1. Changes the `x` of the player by its `speed`.
2. Makes sure the car doesn't leave the road. The road goes from `60px` to `440px` (the rest is the grass and the white lines of the road image).
3. Calls `updatePosition()` so the DOM shows the new position.

Add the following methods to the `Player` class, after `updatePosition()`:

```js
  moveLeft() {
    this.x -= this.speed;

    // the road starts at 60px. Don't let the car drive on the grass
    if (this.x < 60) {
      this.x = 60;
    }

    this.updatePosition();
  }

  moveRight() {
    this.x += this.speed;

    // the road ends at 440px. Don't let the car drive on the grass
    if (this.x + this.width > 440) {
      this.x = 440 - this.width;
    }

    this.updatePosition();
  }
```

> On the right side, we check `this.x + this.width` because `x` is the position of the **left** side of the car. To know where the right side of the car is, we need to add its width.

Before adding the keyboard controls, we can already test these methods! Start the game, open the DevTools console and type `playerObj.moveLeft()` or `playerObj.moveRight()`. Since `playerObj` is a global variable, we can use it from the console.

<br>

## Iteration 5: Handle Keyboard Input

Now let's control the car with the keyboard. In `main.js`, under the `//* EVENT LISTENERS` comment, add a `keydown` event listener that calls the player methods depending on the key pressed:

```js
window.addEventListener("keydown", (event) => {
  if (event.key === "ArrowLeft") {
    playerObj.moveLeft();
  } else if (event.key === "ArrowRight") {
    playerObj.moveRight();
  }
});
```

Start the game and use the arrow keys to move the car. The movement may feel a bit clunky, but it works! We will make it smoother in one of the bonus iterations.

> **Not sure what a key is called?** Add `console.log(event.key)` inside the listener and press the key: the console will show its name. This is very useful for your projects, for example to use the space bar (`" "`) or the `W`, `A`, `S`, `D` keys.

> **Optional:** in this game the car only moves left and right. If you want, you can also move it up and down by following the same logic: add `moveUp()` and `moveDown()` methods to the `Player` class (changing `y` instead of `x`, and keeping the car inside the game box), and call them when `ArrowUp` and `ArrowDown` are pressed.

<br>

### Let's find a bug

Reload the page and, **before** clicking **Start Game**, press the left arrow. Check the console. You should see an error like this one:

```
Uncaught TypeError: Cannot read properties of null (reading 'moveLeft')
```

Let's read it together: we are trying to use `moveLeft` on something that is `null`. Before the game starts, `playerObj` is still `null`, because the player is only created in `gameStart()`. So there is no player to move yet.

To fix it, we stop the function early if there is no player:

```js
window.addEventListener("keydown", (event) => {
  // if the game has not started yet, there is no player to move
  if (playerObj === null) {
    return;
  }

  if (event.key === "ArrowLeft") {
    playerObj.moveLeft();
  } else if (event.key === "ArrowRight") {
    playerObj.moveRight();
  }
});
```

<img src="https://education-team-2020.s3.eu-west-1.amazonaws.com/web-dev/m1/lab-dom-race-car/lab-dom-race-car-start-game-player.gif" width="600" style="display: block; margin: 0 auto" />

<br>

## Iteration 6: Obstacles

In this iteration, we will create the `Obstacle` class. It is very similar to the `Player` class, with one difference: **each obstacle appears in a different place on the road**.

### Create the file

1. In the `js/` folder, create a new file called `obstacle.js`.

2. In the `index.html` file, add a script tag to link the `obstacle.js` file, also before `main.js`:

   ```html
   <script src="./js/player.js" defer></script>
   <script src="./js/obstacle.js" defer></script>
   <script src="./js/main.js" defer></script>
   ```

<br>

### Create the Obstacle class

For the player, all the initial values were always the same, so we didn't pass any arguments to the constructor. For the obstacles, the size, the speed and the image are always the same, but the `x` position **changes for each obstacle**. So `x` is the only value we will pass as an argument when creating a new obstacle.

> **Only pass as arguments the values that change from one object to another.** The rest can be decided by the class itself.

The `Obstacle` class has the same properties as the `Player` class:

- `element` - the image of the red car.
- `x` - received as an argument.
- `y` - starts at `-160`, which is just above the game box. This way, the obstacle slides into the road instead of suddenly appearing on it.
- `width` and `height` - the same size as the player.
- `speed` - how many px the obstacle moves down on each frame of the game loop.

And two methods:

- `updatePosition()` - exactly the same as in the `Player` class.
- `moveDown()` - moves the obstacle down by its `speed` and updates its position.

Inside `obstacle.js`, add the following code:

```js
class Obstacle {
  constructor(x) {
    // create the DOM element and add it to the game box
    this.element = document.createElement("img");
    this.element.src = "./images/redCar.png";
    gameBoxElement.append(this.element);

    // position and size (in px)
    this.x = x; // dynamic: each obstacle appears in a different place
    this.y = -160; // starts just above the game box, so it slides in
    this.width = 80;
    this.height = 160;

    // how many px the obstacle moves down on each frame
    this.speed = 3;

    // initial styles
    this.element.style.position = "absolute";
    this.element.style.width = `${this.width}px`;
    this.element.style.height = `${this.height}px`;

    // place the element in its initial position
    this.updatePosition();
  }

  updatePosition() {
    this.element.style.left = `${this.x}px`;
    this.element.style.top = `${this.y}px`;
  }

  moveDown() {
    this.y += this.speed;
    this.updatePosition();
  }
}
```

<br>

## Iteration 7: Add and Move the Obstacles

Now let's add obstacles to the game and make them move.

### Add a new obstacle

In `main.js`, add a function that creates a new obstacle in a random `x` position and adds it to the `obstaclesArr` array:

```js
function addObstacle() {
  // random number between 60 and 359, so the obstacle is always on the road
  const randomX = Math.floor(Math.random() * 300) + 60;

  const newObstacle = new Obstacle(randomX);
  obstaclesArr.push(newObstacle);
}
```

Here is where we pass the dynamic value to the class: each time we call `addObstacle()`, the new obstacle receives a different `x`.

<br>

### Add obstacles every 2 seconds

We want a new obstacle to appear every 2 seconds. For this, we will use a **second interval**, separate from the game loop. In `gameStart()`, start the new interval and store its id in `obstacleIntervalId`:

```js
function gameStart() {
  // 1. change the screens
  startScreenElement.style.display = "none";
  gameScreenElement.style.display = "flex";

  // 2. add the initial elements of the game
  playerObj = new Player();

  // 3. start the game loop (about 60 times per second)
  gameIntervalId = setInterval(gameLoop, Math.round(1000 / 60));

  // 4. start other intervals
  obstacleIntervalId = setInterval(addObstacle, 2000); // added
}
```

<br>

### Move the obstacles in the game loop

Unlike the player, the obstacles move **all the time**, even if the user doesn't press any key. That's why we move them in the game loop. In `gameLoop()`, loop through all the obstacles and move each one down:

```js
function gameLoop() {
  obstaclesArr.forEach((obstacle) => {
    obstacle.moveDown();
  });
}
```

Start the game. You should see the red cars coming down the road.

<br>

## Iteration 8: Remove the Obstacles

Our game works, but it has a hidden problem. Add this line at the end of `addObstacle()` and start the game:

```js
console.log(obstaclesArr.length);
```

The number keeps growing and growing. The obstacles that leave the road are no longer visible, but **they still exist**: they are still in the array, still in the DOM, and the game loop keeps moving each one of them 60 times per second. The longer we play, the more work the browser has to do, and the game will start to slow down.

This is why it is **very important** to remove the elements of the game that we don't need anymore. Remember the key idea from Iteration 3: the data lives in JavaScript and the DOM only shows it. So removing an obstacle always requires **two actions**, one for each:

1. Remove its element from the **DOM**, so the browser stops drawing it.
2. Remove its object from the **array**, so the game loop stops moving it.

Add the following function to `main.js`:

```js
function removeOffscreenObstacles() {
  // the first obstacle of the array is always the oldest one (the lowest on the road)
  if (obstaclesArr.length > 0 && obstaclesArr[0].y > 600) {
    obstaclesArr[0].element.remove(); // 1. remove it from the DOM
    obstaclesArr.shift(); // 2. remove it from the array
  }
}
```

- We only need to check the **first** obstacle of the array. All obstacles move at the same speed and new ones are added at the end of the array, so the first one is always the one that will leave the road first.
- We check `obstaclesArr.length > 0` first because, at the beginning of the game, there are no obstacles yet, and `obstaclesArr[0]` would be `undefined`.
- `600` is the height of the game box. When `y` is bigger than `600`, the obstacle is completely below the road.

Then call it in the game loop, after moving the obstacles:

```js
function gameLoop() {
  obstaclesArr.forEach((obstacle) => {
    obstacle.moveDown();
  });

  removeOffscreenObstacles(); // added
}
```

Start the game again and check the console: the length of the array now stays small. Once you see it working, you can remove the `console.log()` from `addObstacle()`.

<br>

## Iteration 9: Handling Collisions

The last key part of the game is checking if the player's car crashes into an obstacle.

### The collision function

To check if two elements of the game are touching, we compare the position and size of both elements. You don't need to memorize this function: copy it and use it in your games. It works with **any** two objects that have `x`, `y`, `width` and `height` properties. Notice that it only uses the data of our objects, not the DOM: this is the key idea from Iteration 3 paying off.

```js
function isColliding(element1, element2) {
  return (
    element1.x < element2.x + element2.width &&
    element1.x + element1.width > element2.x &&
    element1.y < element2.y + element2.height &&
    element1.y + element1.height > element2.y
  );
}
```

The function returns `true` if the two elements are touching, and `false` if they are not.

<br>

### Check the collision between the player and the obstacles

Now let's use it. Add a function that checks if the player is touching any of the obstacles, and ends the game if it is:

```js
function checkCollisionPlayerObstacles() {
  obstaclesArr.forEach((obstacle) => {
    if (isColliding(playerObj, obstacle)) {
      console.log("crash!");
      gameOver();
    }
  });
}
```

Call it in the game loop:

```js
function gameLoop() {
  obstaclesArr.forEach((obstacle) => {
    obstacle.moveDown();
  });

  removeOffscreenObstacles();
  checkCollisionPlayerObstacles(); // added
}
```

> We haven't created the `gameOver()` function yet. If you crash now, you will see an error in the console: `gameOver is not defined`. We will create it in the next iteration.

<img src="https://education-team-2020.s3.eu-west-1.amazonaws.com/web-dev/m1/lab-dom-race-car/lab-dom-race-car-start-game-obstacles.gif" width="600" style="display: block; margin: 0 auto" />

<br>

## Iteration 10: Game Over Screen

When the player crashes, the game is over. Add the `gameOver()` function to `main.js`:

```js
function gameOver() {
  // 1. stop all intervals
  clearInterval(gameIntervalId);
  clearInterval(obstacleIntervalId);

  // 2. change the screens
  gameScreenElement.style.display = "none";
  gameOverScreenElement.style.display = "block";
}
```

Stopping **all** the intervals is important. If we only stop the game loop, the obstacle interval would keep creating obstacles in the background, even after the game is over.

Play the game and crash into a red car. You should see the game over screen. The **Restart** button doesn't work yet, that is the first bonus!

Congratulations, the game is complete! :tada:

<br>

<details>
  <summary>See the complete code</summary>

<br>

```js
// js/main.js

//* GLOBAL DOM ELEMENTS

// screens
const startScreenElement = document.querySelector("#start-screen");
const gameScreenElement = document.querySelector("#game-screen");
const gameOverScreenElement = document.querySelector("#game-over-screen");

// game box (the road)
const gameBoxElement = document.querySelector("#game-box");

// buttons
const startBtnElement = document.querySelector("#start-button");


//* GLOBAL GAME VARIABLES

let playerObj = null;
let obstaclesArr = [];

let gameIntervalId = null;
let obstacleIntervalId = null;


//* GLOBAL GAME FUNCTIONS

function gameStart() {
  // 1. change the screens
  startScreenElement.style.display = "none";
  gameScreenElement.style.display = "flex";

  // 2. add the initial elements of the game
  playerObj = new Player();

  // 3. start the game loop (about 60 times per second)
  gameIntervalId = setInterval(gameLoop, Math.round(1000 / 60));

  // 4. start other intervals
  obstacleIntervalId = setInterval(addObstacle, 2000);
}

function gameLoop() {
  obstaclesArr.forEach((obstacle) => {
    obstacle.moveDown();
  });

  removeOffscreenObstacles();
  checkCollisionPlayerObstacles();
}

function addObstacle() {
  // random number between 60 and 359, so the obstacle is always on the road
  const randomX = Math.floor(Math.random() * 300) + 60;

  const newObstacle = new Obstacle(randomX);
  obstaclesArr.push(newObstacle);
}

function removeOffscreenObstacles() {
  // the first obstacle of the array is always the oldest one (the lowest on the road)
  if (obstaclesArr.length > 0 && obstaclesArr[0].y > 600) {
    obstaclesArr[0].element.remove(); // 1. remove it from the DOM
    obstaclesArr.shift(); // 2. remove it from the array
  }
}

function isColliding(element1, element2) {
  return (
    element1.x < element2.x + element2.width &&
    element1.x + element1.width > element2.x &&
    element1.y < element2.y + element2.height &&
    element1.y + element1.height > element2.y
  );
}

function checkCollisionPlayerObstacles() {
  obstaclesArr.forEach((obstacle) => {
    if (isColliding(playerObj, obstacle)) {
      console.log("crash!");
      gameOver();
    }
  });
}

function gameOver() {
  // 1. stop all intervals
  clearInterval(gameIntervalId);
  clearInterval(obstacleIntervalId);

  // 2. change the screens
  gameScreenElement.style.display = "none";
  gameOverScreenElement.style.display = "block";
}


//* EVENT LISTENERS

startBtnElement.addEventListener("click", gameStart);

window.addEventListener("keydown", (event) => {
  // if the game has not started yet, there is no player to move
  if (playerObj === null) {
    return;
  }

  if (event.key === "ArrowLeft") {
    playerObj.moveLeft();
  } else if (event.key === "ArrowRight") {
    playerObj.moveRight();
  }
});
```

<br>

```js
// js/player.js

class Player {
  constructor() {
    // create the DOM element and add it to the game box
    this.element = document.createElement("img");
    this.element.src = "./images/car.png";
    gameBoxElement.append(this.element);

    // position and size (in px)
    this.x = 210;
    this.y = 420;
    this.width = 80;
    this.height = 160;

    // how many px the player moves each time a key is pressed
    this.speed = 20;

    // initial styles
    this.element.style.position = "absolute";
    this.element.style.width = `${this.width}px`;
    this.element.style.height = `${this.height}px`;

    // place the element in its initial position
    this.updatePosition();
  }

  updatePosition() {
    this.element.style.left = `${this.x}px`;
    this.element.style.top = `${this.y}px`;
  }

  moveLeft() {
    this.x -= this.speed;

    // the road starts at 60px. Don't let the car drive on the grass
    if (this.x < 60) {
      this.x = 60;
    }

    this.updatePosition();
  }

  moveRight() {
    this.x += this.speed;

    // the road ends at 440px. Don't let the car drive on the grass
    if (this.x + this.width > 440) {
      this.x = 440 - this.width;
    }

    this.updatePosition();
  }
}
```

<br>

```js
// js/obstacle.js

class Obstacle {
  constructor(x) {
    // create the DOM element and add it to the game box
    this.element = document.createElement("img");
    this.element.src = "./images/redCar.png";
    gameBoxElement.append(this.element);

    // position and size (in px)
    this.x = x; // dynamic: each obstacle appears in a different place
    this.y = -160; // starts just above the game box, so it slides in
    this.width = 80;
    this.height = 160;

    // how many px the obstacle moves down on each frame
    this.speed = 3;

    // initial styles
    this.element.style.position = "absolute";
    this.element.style.width = `${this.width}px`;
    this.element.style.height = `${this.height}px`;

    // place the element in its initial position
    this.updatePosition();
  }

  updatePosition() {
    this.element.style.left = `${this.x}px`;
    this.element.style.top = `${this.y}px`;
  }

  moveDown() {
    this.y += this.speed;
    this.updatePosition();
  }
}
```

<br>

</details>

<br>

## BONUS - Iteration 11: Restart the Game

Let's make the **Restart** button work. First, select it with the other DOM elements:

```js
// buttons
const startBtnElement = document.querySelector("#start-button");
const restartBtnElement = document.querySelector("#restart-button"); // added
```

There are two ways to restart the game.

### Option A: reload the page

The quickest way is to reload the whole page with [`location.reload()`](https://developer.mozilla.org/en-US/docs/Web/API/Location/reload). Everything starts again from zero, as if the user had just opened the page:

```js
restartBtnElement.addEventListener("click", () => {
  location.reload();
});
```

It works, but the user goes back to the start screen, and **everything** is lost. For example, if we wanted to keep the best score of all the games played, reloading the page would erase it.

<br>

### Option B: reset the game (recommended)

The better way is to clean up the game ourselves and start it again. To restart the game, we need to:

1. Remove the player and the obstacles that are still on the road from the DOM.
2. Reset the game variables to their initial values.
3. Hide the game over screen.
4. Start a new game by calling `gameStart()`.

```js
function restartGame() {
  // 1. remove the old elements from the DOM
  playerObj.element.remove();
  obstaclesArr.forEach((obstacle) => {
    obstacle.element.remove();
  });

  // 2. reset the game variables to their initial values
  playerObj = null;
  obstaclesArr = [];

  // 3. hide the game over screen
  gameOverScreenElement.style.display = "none";

  // 4. start a new game
  gameStart();
}
```

And add the event listener under the `//* EVENT LISTENERS` comment:

```js
restartBtnElement.addEventListener("click", restartGame);
```

> Notice that step 2 sets the variables to the same values they had when the page loaded. Every time you add a new game variable (like the score in the next bonus), remember to also reset it here.

<br>

## BONUS - Iteration 12: Points, points, points

To make the game more competitive, let's give the player **1 point** for each obstacle they avoid. The `#score` element is already in the HTML.

1. Select the score element with the other DOM elements:

   ```js
   // stats
   const scoreElement = document.querySelector("#score");
   ```

2. Add a `score` variable with the other game variables:

   ```js
   let score = 0;
   ```

3. When is an obstacle avoided? When it leaves the road without touching the player. We already have a function that runs exactly at that moment: `removeOffscreenObstacles()`. Increase the score there and show it in the DOM:

   ```js
   function removeOffscreenObstacles() {
     // the first obstacle of the array is always the oldest one (the lowest on the road)
     if (obstaclesArr.length > 0 && obstaclesArr[0].y > 600) {
       obstaclesArr[0].element.remove(); // 1. remove it from the DOM
       obstaclesArr.shift(); // 2. remove it from the array

       // the player avoided this obstacle: +1 point
       score++;
       scoreElement.innerText = score;
     }
   }
   ```

4. If you did the previous bonus (Option B), reset the score in `restartGame()`:

   ```js
   // 2. reset the game variables to their initial values
   playerObj = null;
   obstaclesArr = [];
   score = 0; // added
   scoreElement.innerText = score; // added
   ```

**Extra challenge:** use the `#lives` element to give the player 3 lives. Instead of ending the game on the first crash, remove the obstacle that was hit (from the DOM and from the array), subtract one life, and only call `gameOver()` when there are no lives left.

![](https://s3-eu-west-1.amazonaws.com/ih-materials/uploads/upload_e4b1a09cee1b1a827a2c68023d0d2b1f.png)

<br>

## BONUS - Iteration 13: Smooth Movement

Right now, the car jumps 20px every time a key is pressed. If you keep the key pressed, the car waits a moment and then moves in jumps. That is because we are depending on how the keyboard repeats the `keydown` event.

To make the movement smooth, we will change the approach:

- The keys will no longer move the car. They will only say **in which direction** the car should move.
- The game loop will move the car a few px on every frame, in that direction.

### Step 1: add a direction to the player

In the `Player` class, add a `directionX` property, and change the `speed` to a smaller value, because now the car will move on **every frame** (60 times per second) instead of on every key press:

```js
    // how many px the player moves on each frame
    this.speed = 5; // changed

    // -1 = moving left, 0 = not moving, 1 = moving right
    this.directionX = 0; // added
```

<br>

### Step 2: add a move() method

Add a `move()` method to the `Player` class. It moves the car based on its direction:

```js
  move() {
    this.x += this.directionX * this.speed;

    // same road limits as in moveLeft() and moveRight()
    if (this.x < 60) {
      this.x = 60;
    }
    if (this.x + this.width > 440) {
      this.x = 440 - this.width;
    }

    this.updatePosition();
  }
```

Multiplying the direction by the speed gives us the movement of each frame:

- `directionX = -1` → `-1 * 5 = -5`: the car moves 5px to the left.
- `directionX = 1` → `1 * 5 = 5`: the car moves 5px to the right.
- `directionX = 0` → `0 * 5 = 0`: the car doesn't move.

<br>

### Step 3: move the player in the game loop

Since the car now moves on every frame, we need to call `move()` in the game loop:

```js
function gameLoop() {
  playerObj.move(); // added

  obstaclesArr.forEach((obstacle) => {
    obstacle.moveDown();
  });

  removeOffscreenObstacles();
  checkCollisionPlayerObstacles();
}
```

<br>

### Step 4: update the keyboard listeners

Replace the `keydown` listener so it only changes the direction of the player, and add a new `keyup` listener that stops the car when the user releases the arrow key:

```js
window.addEventListener("keydown", (event) => {
  if (playerObj === null) {
    return;
  }

  if (event.key === "ArrowLeft") {
    playerObj.directionX = -1;
  } else if (event.key === "ArrowRight") {
    playerObj.directionX = 1;
  }
});

window.addEventListener("keyup", (event) => {
  if (playerObj === null) {
    return;
  }

  if (event.key === "ArrowLeft" || event.key === "ArrowRight") {
    playerObj.directionX = 0;
  }
});
```

Play the game: the car now moves smoothly while you keep the arrow pressed. The `moveLeft()` and `moveRight()` methods are no longer used, so you can delete them from the `Player` class.

<br>

**Happy coding!** :heart:
