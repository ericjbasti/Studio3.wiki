A Stage is where everything plays out. More than likely it will be the very first line of code you will write for use with Studio.js.

Let's look at a typical instance of this code:

    var stage = new Studio.Stage('myCanvas', {fullscreen:0, resolution: 1});

But you could also keep it simple and write it as:

    var stage = new Studio.Stage();

The first version uses a series of parameters, the first `'myCanvas'` is the dom id of a canvas element

    <canvas id="myCanvas" height="600" width="800"></canvas>

The second is an object that defines some default options for our Stage. We'll go into what all of those are at a later point, but for now its simply good to know they exist.


