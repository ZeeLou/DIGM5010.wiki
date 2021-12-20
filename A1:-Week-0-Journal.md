Below is a plain text version of my notes while researching the terminology used in class.

Basic terms:

A HTML canvas is a rectangular area on an HTML page. By default, a canvas has no border and no content, so it's just empty space until you put something in it. The code for creating a canvas looks like this:

<canvas id="[canvas name]" width="[canvas width]" height="[canvas height]" />

All three of the above are required. [canvas name] is where you should type the ID of your canvas, which should also be in the graphics script for that canvas, so that the right graphics go to the right <canvas>.

To add a border, use the <style> attribute:

<canvas id="myCanvas" width="200" height="100" style="border:1px solid #000000;" />

A JavaScript function is a block of code designed to perform a particular task.

A JavaScript function is executed when "something" invokes it (calls it).

A JavaScript function is defined with the function keyword, followed by a name, followed by parentheses ().

Function names can contain letters, digits, underscores, and dollar signs (same rules as variables).

The parentheses may include parameter names separated by commas:
(parameter1, parameter2, ...)

The code to be executed, by the function, is placed inside curly brackets: {}

Function parameters are listed inside the parentheses () in the function definition.

Function arguments are the values received by the function when it is invoked.

Inside the function, the arguments (the parameters) behave as local variables.

The JavaScript syntax defines two types of values:

* Fixed values

* Variable values

* Fixed values are called Literals.

Variable values are called Variables.

JavaScript uses arithmetic operators ( + - * / ) to compute values

JavaScript uses an assignment operator ( = ) to assign values to variables

JavaScript keywords are used to identify actions to be performed.

The let keyword tells the browser to create variables

Not all JavaScript statements are "executed".

Code after double slashes // or between /* and */ is treated as a comment.

Comments are ignored, and will not be executed

Variables are containers for storing data (values).

In this example, x, y, and z, are variables, declared with the var keyword

The const keyword was introduced in ES6 (2015).

Variables defined with const cannot be Redeclared.

Variables defined with const cannot be Reassigned.

Variables defined with const have Block Scope.

HTML events are "things" that happen to HTML elements.

When JavaScript is used in HTML pages, JavaScript can "react" on these events.

An HTML event can be something the browser does, or something a user does.

Here are some examples of HTML events:

* An HTML web page has finished loading

* An HTML input field was changed

* An HTML button was clicked

Often, when events happen, you may want to do something.

JavaScript lets you execute code when events are detected.

HTML allows event handler attributes, with JavaScript code, to be added to HTML elements.


/TBC





***




Tutorials might be useful for creation research:

Audio Visualizer https://www.youtube.com/watch?v=VXWvfrmpapI

Building Synth https://marcgg.com/blog/2016/11/01/javascript-audio

Oscillator Node https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode

Sequencer https://marcgg.com/blog/2016/11/21/chiptune-sequencer-multiplayer/

