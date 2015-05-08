# Class SimpleSlickGame

java.lang.Object
org.newdawn.slick.BasicGame
example.SimpleSlickGame
All Implemented Interfaces:
org.newdawn.slick.ControlledInputReciever, org.newdawn.slick.ControllerListener, org.newdawn.slick.Game, org.newdawn.slick.InputListener, org.newdawn.slick.KeyListener, org.newdawn.slick.MouseListener

public class SimpleSlickGame
extends org.newdawn.slick.BasicGame

## Field Summary

# Fields 
**Modifier and Type**	
**Field and Description**

boolean	play 
static int	score 
org.newdawn.slick.Sound	soundThrust
 
## Constructor Summary

#Constructors 
**Constructor and Description**

SimpleSlickGame(java.lang.String gamename)
The SimpleSlickGame class includes the methods init(), update(), render() and main().

## Method Summary

# Methods 
**Modifier and Type**	
**Method and Description**

void init(org.newdawn.slick.GameContainer gc) 

static void main(java.lang.String[] args) 

void render(org.newdawn.slick.GameContainer gc, org.newdawn.slick.Graphics g) 

void update(org.newdawn.slick.GameContainer gc, int i) 

Methods inherited from class org.newdawn.slick.BasicGame

closeRequested, controllerButtonPressed, controllerButtonReleased, controllerDownPressed, controllerDownReleased, controllerLeftPressed, controllerLeftReleased, controllerRightPressed, controllerRightReleased, controllerUpPressed, controllerUpReleased, getTitle, inputEnded, inputStarted, isAcceptingInput, keyPressed, keyReleased, mouseClicked, mouseDragged, mouseMoved, mousePressed, mouseReleased, mouseWheelMoved, setInput
Methods inherited from class java.lang.Object

equals, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

## Field Detail

soundThrust

public org.newdawn.slick.Sound soundThrust
play
public boolean play
score
public static int score

##Constructor Detail

SimpleSlickGame

public SimpleSlickGame(java.lang.String gamename)
The SimpleSlickGame class includes the methods init(), update(), render() and main().
Parameters:
gamename -

## Method Detail

init
public void init(org.newdawn.slick.GameContainer gc)
          throws org.newdawn.slick.SlickException
Specified by:
init in interface org.newdawn.slick.Game
Specified by:
init in class org.newdawn.slick.BasicGame
Throws:
org.newdawn.slick.SlickException

update
public void update(org.newdawn.slick.GameContainer gc,
          int i)
            throws org.newdawn.slick.SlickException
Specified by:
update in interface org.newdawn.slick.Game
Specified by:
update in class org.newdawn.slick.BasicGame
Throws:
org.newdawn.slick.SlickException

render
public void render(org.newdawn.slick.GameContainer gc,
          org.newdawn.slick.Graphics g)
            throws org.newdawn.slick.SlickException
Throws:
org.newdawn.slick.SlickException

main
public static void main(java.lang.String[] args)