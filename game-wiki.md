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