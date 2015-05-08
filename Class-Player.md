# Class Player

java.lang.Object
example.Player

public class Player
extends java.lang.Object

## Field Summary

### Fields 
**Modifier and Type**	
**Field and Description**

static org.newdawn.slick.Sound	soundThrust 
static org.newdawn.slick.Sound	warning 

## Constructor Summary

### Constructors 
**Constructor and Description**

Player() 

## Method Summary

### Methods 
**Modifier and Type**	
**Method and Description**

static boolean	onCollision(org.newdawn.slick.geom.Shape a)
boolean method to detect onCollision between two shapes.

static boolean	playerOffScreen(org.newdawn.slick.GameContainer gc)
boolean method for detecting if the player is hits the screen window.

static void	playerPosition()
Void method for updating player position based on speed and gravity.

static void	playerRenderer(org.newdawn.slick.Graphics g, float rotateState, org.newdawn.slick.GameContainer gc)
Void method for rendering the player.

static float[]	playerStates(org.newdawn.slick.GameContainer gc)
float[] method which fills an array with angle and rotate state.

static void	playerThrust(org.newdawn.slick.GameContainer gc, float angleState)
Void method for player thrust.
Methods inherited from class java.lang.Object

equals, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait
Field Detail

soundThrust

public static org.newdawn.slick.Sound soundThrust
warning

public static org.newdawn.slick.Sound warning

## Constructor Detail

Player
public Player()

## Method Detail

playerThrust
public static void playerThrust(org.newdawn.slick.GameContainer gc,
                float angleState)
Void method for player thrust.
Parameters:
gc, - Game functionality library included in the Slick2D engine.
angleState, - takes in a float variable called angleState which controls the direction the player is going.

playerPosition
public static void playerPosition()
Void method for updating player position based on speed and gravity.

playerRenderer
public static void playerRenderer(org.newdawn.slick.Graphics g,
                  float rotateState,
                  org.newdawn.slick.GameContainer gc)
Void method for rendering the player.
Parameters:
g, - Graphics rendering library included in the Slick2D engine.
rotateState, - the rotation orientation of the player in angles, used for displaying the player polygon correctly.
gc, - Game functionality library included in the Slick2D engine.

onCollision
public static boolean onCollision(org.newdawn.slick.geom.Shape a)
boolean method to detect onCollision between two shapes.
Parameters:
a, - takes a shape as an input.

playerOffScreen
public static boolean playerOffScreen(org.newdawn.slick.GameContainer gc)
boolean method for detecting if the player is hits the screen window.
Parameters:
gc, - Game functionality library included in the Slick2D engine.

playerStates
public static float[] playerStates(org.newdawn.slick.GameContainer gc)
float[] method which fills an array with angle and rotate state.
Parameters:
gc, - gc, Game functionality library included in the Slick2D engine.