# Using the Turtle

## Introduction

The Purplepixie Turtle is a very simple programming environment using Javascript. It has a small set of commands which can be used to draw different shapes onto the screen. You do this by moving the turtle (forward, backward, rotation) and choosing then the pen is down (drawing) and up (not drawing) as well as the colour.

You can write a series of commands in the code window and then press Execute, or you can just put a single command into the box and click Go.

## Commands

* **forward(d)** - move forward _d_ units
* **backward(d)** - move backward _d_ units
* **left(d)** - turn left _d_ degrees
* **right(d)** - turn right _d_ degrees
* **penup()** - lift the pen up (stop drawing)
* **pendown()** - put the pen down (start drawing)
* **colour(c)** - change the colour to c (see below for colour options)

## Example 1

Let's look at an example, draw a line forward 10 units then have a gap of 10 units then another line of 10 pixels.

    forward(10);
    penup();
    forward(10);
    pendown();
    forward(10);

Here we go forward for 10 before lifting the pen (stopping drawing), going forward another 10, putting the pen down, and drawing another line.

## Examples

There are lots of other examples available to load - click on the "Load" button and choose from the list.

## Colours

Colours are Javascript/HTML colours so can either be a Hex code '#RRGGBB' ([more information and examples](https://www.w3schools.com/colors/colors_picker.asp)) or a colour name i.e. 'black' ([more information](https://www.w3schools.com/tags/ref_colornames.asp))

    colour('red');
    forward(10);
    colour('blue');
    forward(10);
