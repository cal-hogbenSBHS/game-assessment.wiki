program = gravity rush

how to play: press spacebar to jump over the bullshit 

how to win: you cant win just get high score

how to lose: die

variables: points, jump height, obstacle height, speed, xpos, ypos, gravity, 

constants: 1 life,

will need:

class Player {
  constructor(x, y, w, h, c, xSpeed, ySpeed) {
    this.x = x;
    this.y = y;
    this.w = w;
    this.h = h;
    this.c = c;
    this.xSpeed = xSpeed;
    this.ySpeed = ySpeed;
  }

  drawRect() {
    canvasContext.fillStyle = this.c;
    canvasContext.fillRect(this.x, this.y, this.w, this.h);
  }

  playerMove() {
    
    if(rightPressed) {
      this.x += this.xSpeed;
      if(this.x > canvas.width){ // once out of right screen wrap to left 
        this.x = 0;
      }
    }
    if(leftPressed) {
      this.x -= this.xSpeed;
      if(this.x < 0){ // once out of left side of screen wrap to right
        this.x = canvas.width - this.w;
      }
    }
    if(upPressed && this.y > 0){ // cant go out of top of screen
      this.y -= this.ySpeed;
    }
    if(downPressed && this.y + this.h < canvas.height){ // cant go out of bottom of screen
      this.y += this.ySpeed;
    }
  }


}

 var pXpos = 0;
  var pYpos = 0;
  var pXspeed = 5;
  var pYspeed = 5;
  const P_SIZE = 20;

  // key codes
  const UP_KEY = 87;
  const DOWN_KEY = 83;
  const LEFT_KEY = 65;
  const RIGHT_KEY = 68;
  const SPACE_KEY = 32;
  var upPressed = false;
  var downPressed = false;
  var leftPressed = false;
  var rightPressed = false;
  var spacePressed = false;

  var player = new Player(pXpos, pYpos, P_SIZE, P_SIZE, 'red', pXspeed, pYspeed);

  var setUp = true;




new rivised version: 

program: gravity rush

how to play: gravity switch platform to platform to gain points 

how to win: you cannot win only gain a high score

how to lose: lose a life then die

variables: points, grav rate, plat height, plat speed, xpos, ypov,

constants: 1 lives

array: make platforms


function makePlatforms() { // makes array of platforms
    var platLength = Math.floor(Math.random() * (canvas.width * 0.3 - canvas.width * 0.25) + canvas.width * 0.25);
    // console.log(canvas.width)
    var platHeight = 21;
    var platXpos = canvas.width + platCounter * platLength;
    var platYpos = 1;

    if (platCounter % 2 == 0 || platCounter == 0) {
      platYpos = 0 + Math.floor(Math.random() * (platHeight * 3));
    } else {
      platYpos = canvas.height - Math.floor(Math.random() * (platHeight * 3));
    }

    var platXspeed = Math.floor(Math.random() * (4 - 2) + 2) * (platmaxSpeed - platminSpeed) + platminSpeed;

    platCounter++
    var platform = {
      platXpos: platXpos,
      platYpos: platYpos,
      platLength: platLength,
      platHeight: platHeight,
      platXspeed: platXspeed,
    }

    var platform = new Platform(platXpos, platYpos, platLength, platHeight, "black", platXspeed);

    platforms.push(platform);


  } // end func
</script>




functions:

 function mainloop() {
    if (gameRun) {


      if (setUp) {
        for (var i = 0; i < 10; i++) {
          makePlatforms();
        }
        setUp = false;

      }
      drawImgs(BG, 0, 0, canvas.width, canvas.height);
      if (initialInput) {
        player.playerMove();

      }

      player.drawimgs(player.playerImgs, player.pXpos, player.pYpos, player.P_SIZE, player.P_SIZE) // player
      player.hasCollided();


      if (spacePressed && holding == false) { // responcible for grav change
        player.changeGravity();
      }

      if (platforms.length > 0) {
        platforms.forEach(function (plat, i, array) {
          plat.drawPlat();
          plat.movePlat();
        });
      }

      drawText('score: ' + score, canvas.width * 0.01, 20, '15px century gothic', 'white'); // draws score counter
      drawText('lives: ' + lives, canvas.width * 0.01, 50, '15px century gothic', 'white'); // draws lives counter


      if (lives < 0) {
        gameRun = false;
      }
      if (score < 0) {
        //lives--;
        score = 500;
      }
    } else {
      colorRect(0, 0, canvas.width, canvas.height, 'black'); // when lives <0 death screen occurs
      drawText('Game over ' + username + ' your score was ' + score, canvas.width * 0.2, canvas.height / 2,
        '25px century gothic', 'red'); // be death screen

    }

  } // end func





function keyPressed(evt) {
    if (evt.keyCode == LEFT_KEY) {
      leftPressed = true;
    }
    if (evt.keyCode == RIGHT_KEY) {
      rightPressed = true;
    }
    if (evt.keyCode == SPACE_KEY) {
      spacePressed = true;
      initialInput = true;
    }
  }// end func




function drawText(msg, x, y, f, c) {
    canvasContext.font = f;
    canvasContext.fillStyle = c;
    canvasContext.fillText(msg, x, y);

  } // end func




function keyReleased(evt) {
    if (evt.keyCode == LEFT_KEY) {
      leftPressed = false;
    }
    if (evt.keyCode == RIGHT_KEY) {
      rightPressed = false;
    }
    if (evt.keyCode == SPACE_KEY) {
      holding = false;
      spacePressed = false;
    }
  } // end func



 function colorRect(x, y, w, h, c) {
    canvasContext.fillStyle = c;
    canvasContext.fillRect(x, y, w, h);
  } // end func



function drawImgs(src, x, y, w, h) {
    canvasContext.drawImage(src, x, y, w, h);
  } //end func




platforms.forEach(function (platform, i) {
      if (self.hasHitPlatform(platform)) {

        if (self.y + self.h >= platform.y && self.y + self.h < platform.y + platform.h) {
          if (self.y > canvas.height / 2) {
            self.y -= 1;
            self.yVel = -0.1;
            console.log('feet land')
            score += 5; // resposnsible for increase in score
          }
        } // onscreen

        if (self.y <= platform.y + platform.h && self.y < canvas.height / 2) { // if moving down to get the character to move up until not touching platform
          self.y += 1;
          self.yVel = 0.1;
          console.log('head land');
          score += 5;
        }

        if (self.x + self.w >= platform.x - 1 && self.y > platform.y + platform.h / 2 &&
          self.x > platform.x) {
          self.x -= 4;
        }

      }

    }); // end func




will need: 

player.js 

class Player {
  constructor(image, x, y, w, h, c, xSpeed, yVel, rate, imgMode) {
    this.image = image
    this.x = x;
    this.y = y;
    this.w = w;
    this.h = h;
    this.c = c;
    this.xSpeed = xSpeed;
    this.yVel = yVel;
    this.rate = rate;
    this.imgMode = imgMode;
  }

  drawimgs() {
    canvasContext.drawImage(this.image, this.x, this.y, this.w, this.h); //draws palyer image
  }

  changeGravity() {
    console.log(this.rate);
    holding = true;
    if (this.rate >= 0) {
      this.y += 2;
      this.yVel = 1; // if postive or negative this.rate = 1 or -1
      this.rate = 1;
      this.imgMode = 1;
    } else {
      this.y += -2;
      this.yVel = -1; // if postive or negative this.rate = 1 or -1
      this.imgMode = 0;
      this.rate = -1;
    }
    this.rate *= -1;
  }

  playerMove() {
    this.y += this.yVel; //Gravity
    this.yVel += this.rate;

    if (this.y > canvas.height) {
      this.y = 0

      lives--;
    }

    if (this.y < 0) {
      this.y = canvas.height - this.h;
      lives--;
    }

    if (rightPressed) {
      this.x += this.xSpeed;
      if (this.x > canvas.width) { // once out of right screen wrap to left 
        this.x = 0;
        lives--;
      }
    }

    if (leftPressed) {
      this.x -= this.xSpeed;
      if (this.x < 0) { // once out of left side of screen wrap to right
        this.x = canvas.width - this.w;
        lives--;
      }

    }



  }

  plarformHit(item) {
    return (this.x <= (item.x + item.w) && (this.x + this.w) >= item.x) &&
      (this.y <= (item.y + item.h) && (this.y + this.h) >= item.y);

  }

  hasHitPlatform(platform) {
    return this.plarformHit(platform);
  }

  hasCollided() {
    var self = this;
    var collided = true;

    platforms.forEach(function (platform, i) {
      if (self.hasHitPlatform(platform)) {

        if (self.y + self.h >= platform.y && self.y + self.h < platform.y + platform.h) {
          if (self.y > canvas.height / 2) {
            self.y -= 1;
            self.yVel = -0.1;
            console.log('feet land')
            score += 5; // resposnsible for increase in score
          }
        } // onscreen

        if (self.y <= platform.y + platform.h && self.y < canvas.height / 2) { // if moving down to get the character to move up until not touching platform
          self.y += 1;
          self.yVel = 0.1;
          console.log('head land');
          score += 5;
        }

        if (self.x + self.w >= platform.x - 1 && self.y > platform.y + platform.h / 2 &&
          self.x > platform.x) {
          self.x -= 4;
        }

      }

    }); // end func
    score--;
  }
}

platform.js

lass Platform {
   constructor(x, y, w, h, c, xSpeed) {
     //  this.image = image
     this.x = x;
     this.y = y;
     this.w = w;
     this.h = h;
     this.c = c;
     this.xSpeed = xSpeed;

   }

   drawPlat() { //draws platforms
     canvasContext.fillStyle = this.c;
     canvasContext.fillRect(this.x, this.y, this.w, this.h);
   }

   movePlat() {
     this.x -= this.xSpeed;

     if (this.x < 0) {
       this.x = canvas.width;
     }
   }




 }

 game html:

<!doctype html>

<head>
  <title>gravity switch</title>
  <h1>just keep switching</h1>
  <script src="player.js"></script>
  <script src="platform.js"></script>
</head>

<style>
  body {

    /* background-repeat: none; */
    background-size: 100vw 100vh;
    background-color: black;
    text-align: center;
  }

  button {
    display: block;
    margin: 10px auto;
    width: 10%;
    font-size: 20px;
    color: black;
    background-color: firebrick;

  }

  canvas {
    display: block;
    margin: 10vh auto;


  }

  h1 {
    color: violet;

  }
</style>



<body>

  <canvas id="gameCanvas" width="800" height="600">
    
  </canvas>

</body>
<button onclick="location.reload();">Respawn</button>
<p style="color: red;"> instructions: Right and left arrow keys to move, spacebar to shift gravity, touch the platforms for points. </p>

<script>
  var canvas, canvasContext;

  window.onload = function () {

    canvas = document.getElementById('gameCanvas');
    canvasContext = canvas.getContext('2d');

    document.addEventListener('keydown', keyPressed);
    document.addEventListener('keyup', keyReleased);

    setInterval(mainloop, 1000 / 50);
  } // end func

  var username = "";
  while (username == '' || username == null) {
    username = prompt('what is your name?'); //prompts username input
  }

  var difficulty = '';
  var difficultypass = false;
  while (difficultypass == false) {
    difficulty = prompt("select the difficulty: easy, medium, hard", "easy"); //prompts difficulty input

    difficulty = difficulty.toLowerCase()

    if (difficulty == 'easy' || difficulty == 'medium' || difficulty == 'hard') {
      difficultypass = true;
      console.log("easy");
    }
  }


  //enemy difficulties

  var platmaxSpeed = 0;
  var platminSpeed = 0;

  if (difficulty == 'easy') { //easy difficulty platform speeds
    platmaxSpeed = 2;
    platminSpeed = 1;
  }

  if (difficulty == 'medium') { //medium difficulty platform speeds
    platmaxSpeed = 8;
    platminSpeed = 4;
  }
  if (difficulty == 'hard') { //hard difficulty platform speeds
    platmaxSpeed = 12;
    platminSpeed = 8;
  }

  // variables
  var pXpos = 380;
  var pYpos = 300;
  var pXspeed = 5;
  var pYspeed = 5;
  const P_SIZE = 50;
  var gravityRate = 0.5;

  var obstacle = 0.3;




  // key code
  const LEFT_KEY = 65;
  const RIGHT_KEY = 68;
  const SPACE_KEY = 32;
  var leftPressed = false;
  var rightPressed = false;
  var spacePressed = false;
  var score = 100;
  var lives = 1;
  var deaths = 0;
  var setUp = true;
  var gameRun = true;



  // player and backgrounds image sources 
  var playerImg = new Image();
  playerImg.src = 'images/sprite.png';

  var playerImg2 = new Image();
  playerImg2.src = 'images/sprite2.png';

  var imgMode = 0;
  var playerImgs = [playerImg, playerImg2]

  var player = new Player(playerImgs[imgMode], pXpos, pYpos, P_SIZE, P_SIZE, 'red', pXspeed, pYspeed, gravityRate,
    imgMode);

  var BG = new Image();
  BG.src = 'images/BG.jpg';

  var setUp = true;
  var initialInput = false;

  function mainloop() {
    if (gameRun) {


      if (setUp) {
        for (var i = 0; i < 10; i++) {
          makePlatforms();
        }
        setUp = false;

      }
      drawImgs(BG, 0, 0, canvas.width, canvas.height);
      if (initialInput) {
        player.playerMove();

      }

      player.drawimgs(player.playerImgs, player.pXpos, player.pYpos, player.P_SIZE, player.P_SIZE) // player
      player.hasCollided();


      if (spacePressed && holding == false) { // responcible for grav change
        player.changeGravity();
      }

      if (platforms.length > 0) {
        platforms.forEach(function (plat, i, array) {
          plat.drawPlat();
          plat.movePlat();
        });
      }

      drawText('score: ' + score, canvas.width * 0.01, 20, '15px century gothic', 'white'); // draws score counter
      drawText('lives: ' + lives, canvas.width * 0.01, 50, '15px century gothic', 'white'); // draws lives counter


      if (lives < 0) {
        gameRun = false;
      }
      if (score < 0) {
        //lives--;
        score = 500;
      }
    } else {
      colorRect(0, 0, canvas.width, canvas.height, 'black'); // when lives <0 death screen occurs
      drawText('Game over ' + username + ' your score was ' + score, canvas.width * 0.2, canvas.height / 2,
        '25px century gothic', 'red'); // be death screen

    }

  } // end func

  var holding = false;

  function keyPressed(evt) {
    if (evt.keyCode == LEFT_KEY) {
      leftPressed = true;
    }
    if (evt.keyCode == RIGHT_KEY) {
      rightPressed = true;
    }
    if (evt.keyCode == SPACE_KEY) {
      spacePressed = true;
      initialInput = true;
    }
  }// end func

  function drawText(msg, x, y, f, c) {
    canvasContext.font = f;
    canvasContext.fillStyle = c;
    canvasContext.fillText(msg, x, y);

  } // end func



  function keyReleased(evt) {
    if (evt.keyCode == LEFT_KEY) {
      leftPressed = false;
    }
    if (evt.keyCode == RIGHT_KEY) {
      rightPressed = false;
    }
    if (evt.keyCode == SPACE_KEY) {
      holding = false;
      spacePressed = false;
    }
  } // end func

  function colorRect(x, y, w, h, c) {
    canvasContext.fillStyle = c;
    canvasContext.fillRect(x, y, w, h);
  } // end func

  function drawImgs(src, x, y, w, h) {
    canvasContext.drawImage(src, x, y, w, h);
  } //end func

  var platCounter = 0;
  var platforms = [];


  function makePlatforms() { // makes array of platforms
    var platLength = Math.floor(Math.random() * (canvas.width * 0.3 - canvas.width * 0.25) + canvas.width * 0.25);
    // console.log(canvas.width)
    var platHeight = 21;
    var platXpos = canvas.width + platCounter * platLength;
    var platYpos = 1;

    if (platCounter % 2 == 0 || platCounter == 0) {
      platYpos = 0 + Math.floor(Math.random() * (platHeight * 3));
    } else {
      platYpos = canvas.height - Math.floor(Math.random() * (platHeight * 3));
    }

    var platXspeed = Math.floor(Math.random() * (4 - 2) + 2) * (platmaxSpeed - platminSpeed) + platminSpeed;

    platCounter++
    var platform = {
      platXpos: platXpos,
      platYpos: platYpos,
      platLength: platLength,
      platHeight: platHeight,
      platXspeed: platXspeed,
    }

    var platform = new Platform(platXpos, platYpos, platLength, platHeight, "black", platXspeed);

    platforms.push(platform);


  } // end func
</script>


 




