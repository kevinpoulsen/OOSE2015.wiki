
### **Class GameMaster**

java.lang.Object
example.GameMaster

public class GameMaster
extends java.lang.Object
Constructor Summary

# **Constructors **
**Constructor and Description**

GameMaster() 


## **Method Summary **

# **Methods ** 
**Modifier and Type	Method and Description **

static boolean	enterClick(org.newdawn.slick.GameContainer gc)
boolean method that listens to key click.

static void	gameOver()
void method that resets all variables in the game and generate a new map.

static void	gameWon()
void method that resets all variables in the game and generate a new map, except score.

static void	GUIRenderOne(org.newdawn.slick.Graphics g, int ScreenWidth, int ScreenHeight)
void method for rendering GUI needed for gameState 1.

static void	GUIrenderThree(org.newdawn.slick.Graphics g, int score, int screenWidth, int screenHeight)
void method for rendering GUI needed for gameState 3.

static void	GUIRenderTwo(org.newdawn.slick.Graphics g, int score, int screenWidth, int screenHeight)
void method for rendering GUI needed for gameState 2.

static void	GUIRenderZero(org.newdawn.slick.Graphics g, int screenWidth, int screenHeight)
void method for rendering GUI needed for gameState 0.

static boolean	rClick(org.newdawn.slick.GameContainer gc)
boolean method that listens to key click.

static void	timer()
Creates timer, based on System.currentTimeMillis().

static boolean	wClick(org.newdawn.slick.GameContainer gc)
boolean method that listens to key click.

Methods inherited from class java.lang.Object
equals, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait

# **Constructor Detail **

GameMaster
public GameMaster()
Method Detail

timer
public static void timer()
Creates timer, based on System.currentTimeMillis(). Using the constant variable startTime and subtracting that from System.currentTimeMillis() to store the time passed by since the start of the game.

enterClick
public static boolean enterClick(org.newdawn.slick.GameContainer gc)
boolean method that listens to key click. (ENTER)
Parameters:
gc, - Game functionality library included in the Slick2D engine.
Returns:
true/false

rClick
public static boolean rClick(org.newdawn.slick.GameContainer gc)
boolean method that listens to key click. (R)
Parameters:
gc, - Game functionality library included in the Slick2D engine.
Returns:
true/false

wClick
public static boolean wClick(org.newdawn.slick.GameContainer gc)
boolean method that listens to key click. (W)
Parameters:
gc, - Game functionality library included in the Slick2D engine.
Returns:
true/false

GUIRenderZero
public static void GUIRenderZero(org.newdawn.slick.Graphics g,
                 int screenWidth,
                 int screenHeight)
void method for rendering GUI needed for gameState 0.
Parameters:
g, - Graphics rendering library included in the Slick2D engine.
screenWidth, - the width of the game screen, used in the method to display the graphics in relation to the width.
screenHeight, - the height of the game screen, used in the method to display the graphics in relation to the height.

GUIRenderOne
public static void GUIRenderOne(org.newdawn.slick.Graphics g,
                int ScreenWidth,
                int ScreenHeight)
void method for rendering GUI needed for gameState 1.
Parameters:
g, - Graphics rendering library included in the Slick2D engine.
screenWidth, - the width of the game screen, used in the method to display the graphics in relation to the width.
screenHeight, - the height of the game screen, used in the method to display the graphics in relation to the height.

GUIRenderTwo
public static void GUIRenderTwo(org.newdawn.slick.Graphics g,
                int score,
                int screenWidth,
                int screenHeight)
void method for rendering GUI needed for gameState 2.
Parameters:
g, - Graphics rendering library included in the Slick2D engine.
score, - the score integer is used for displaying the score.
screenWidth, - the width of the game screen, used in the method to display the graphics in relation to the width.
screenHeight, - the height of the game screen, used in the method to display the graphics in relation to the height.

GUIrenderThree
public static void GUIrenderThree(org.newdawn.slick.Graphics g,
                  int score,
                  int screenWidth,
                  int screenHeight)
void method for rendering GUI needed for gameState 3.
Parameters:
g, - Graphics rendering library included in the Slick2D engine.
score, - the score integer is used for displaying the score.
screenWidth, - the width of the game screen, used in the method to display the graphics in relation to the width.
screenHeight, - the height of the game screen, used in the method to display the graphics in relation to the height.

gameOver
public static void gameOver()
void method that resets all variables in the game and generate a new map.

gameWon
public static void gameWon()
void method that resets all variables in the game and generate a new map, except score.