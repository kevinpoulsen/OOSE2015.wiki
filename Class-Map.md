# Class Map 

java.lang.Object
example.Map

public class Map
extends java.lang.Object

## Field Summary

### Fields 
**Modifier and Type**	
**Field and Description**

static org.newdawn.slick.geom.Shape	mapShape 
static org.newdawn.slick.geom.Rectangle	rectOne 
static org.newdawn.slick.geom.Rectangle	rectThree 
static org.newdawn.slick.geom.Rectangle	rectTwo 

## Constructor Summary

### Constructors 
**Constructor and Description**

Map() 

## Method Summary

### Methods 
**Modifier and Type**
**Method and Description**

static float[]	mapGeneration()
Method return a array with random generated values, the method random generates the array used for displaying the map.

static void	mapRenderer(org.newdawn.slick.Graphics g, float[] arr)
void method for rendering the map graphics.
Methods inherited from class java.lang.Object

equals, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait
Field Detail

mapShape

public static org.newdawn.slick.geom.Shape mapShape
rectOne

public static org.newdawn.slick.geom.Rectangle rectOne
rectTwo

public static org.newdawn.slick.geom.Rectangle rectTwo
rectThree

public static org.newdawn.slick.geom.Rectangle rectThree

## Constructor Detail

Map
public Map()

## Method Detail

mapGeneration
public static float[] mapGeneration()
Method return a array with random generated values, the method random generates the array used for displaying the map.
Returns:
an array of floats, pointArr.

mapRenderer
public static void mapRenderer(org.newdawn.slick.Graphics g,
               float[] arr)
void method for rendering the map graphics.
Parameters:
g, - Graphics rendering library included in the Slick2D engine.
arr, - takes float array as input for drawing the map polygon.