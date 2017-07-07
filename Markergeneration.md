[go back to: storage](https://github.com/derElias/udvide-Server/wiki/storage)

# How to use it?

## general usage

You have to call generateMarker(img,txt,side,callback)
with an image element to fill as img,
a string txt as text to be placed in the middle
a number for the sidelength "side", usually 1000, 500-2000 could be useable.
a callback method callback, which will be called as soon as the image has finished loading (required to extract the result)

in the Backend you'll find a sample function

    function markerGen_Sample() {
        // requires colors.js
        let test = document.getElementById('test');
    
        let img = document.createElement('img');
        generateMarker(img, '', 1000, function () {});
    
        test.appendChild(img);
    }

you can see its results on udvide.js.preview.php

## advanced

you can influence the markers colors by changing the values in the array "markerGenSettings" from lines 2-32 with inline docu.

For more information see #color.js

# How it works

basically this way:
1. get the context of the canvas
2. draw a rectangle filling the whole thing
3. generate side/3 triangles like this:
  3.1. get a random point on the canvas
  3.2. get the maximum distance decreasing each iteration to make later generated triangles smaller  
(in case you didn't know: the later the further in the front they appear)
  3.3. get 2 random points within the canvas and within the calculated maximum distance as sidelength for a rectangle with  point 1 in its center
  3.3 draw it, fill it  
4. load the logo
5. convert to dataURI and call the callback method

[<div align="right">go on to: colors](https://github.com/derElias/udvide-Server/wiki/colors.js)