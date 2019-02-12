When I was working on assignment 2, I tried to make it more complicated than I needed to. I added a margin to display shapes and texts around the actual program. Initially, I was trying to make the shapes move horizontally, which I believe can be done by changing the Y value of the program. 

```
float x, y;
float x1, x2, y1, y2, shapeSize, stepY;

void setup() {
  //set screen size
  size(700, 700);
  //set background color
  background(0);

  x=width/32;  //reference point x-axis
  y=height/8;  //reference point y-axis
}

void draw() {
  //some background
  background(0);

  //set up play area
  stroke(255);
  strokeWeight (2);
  noFill();
  rect (width/8, height/8, width*6/8, height*6/8); 

  //playarea parameters
  //left:x=width/8;
  //top:y=height/8;
  //right:x=width*7/8;
  //bottom:y=height*7/8;

  //display background text
  String message = "Hello, Welcome to NYU Bouncy Ball";
  String message2 = "Click on the Play Area to Drop the NYU Ball";
  textAlign (CENTER);
  textSize (18);
  fill(255);
  text(message, width/2, height/12);
  text(message2, width/2, height*11/12);


  //some art/shapes in margin

  //left side
  //initialize variabyles
  shapeSize=width/16; //all shapes have same width&height
  //increments
  stepY=5;
  //start shapes
  noStroke();

  //shape #1

  //set location
  x1=x;
  x2=x+shapeSize;
  y1=y;
  y2=y+shapeSize;
  //draw shape
  fill(random (256), random (256), random (256));
  quad(x1, y1, x2, y1, x1, y2, x2, y2);
  //incremental motion
  y=(y+stepY);
  if (y < shapeSize) {
    stepY = -stepY;
  }
  if (y > height-shapeSize) {
    stepY = -stepY;
  }
}

```

It works with the `%` wrapping but I wanted it to bounce with the `if()`.