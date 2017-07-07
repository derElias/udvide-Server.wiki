[go back to: Markergeneration](https://github.com/derElias/udvide-Server/wiki/Markergeneration)

# How to use?

call colors_GetRandomColorBetween(arr) with
arr being an array of hex-format colors (either "#fff" or "#f0d0c0")
returns a color in the same format from within the polymesh the inputs create if you visualize the colorspace as a 3D RGB system.

## Sample

There is a sample method in colors.js It will create a color between white, red, yellow and magenta and log it to console.

    function colors_Sample() {
        // get a Value from a 2d polygon (in 3d rgb space the red = 255 plane):
        let c = ["#fff","#f00","#ff0","#f0f"];
        // throw stuff at it until its almost dead (reduced to one color)
        let log = colors_GetRandomColorBetween(c);
        // finally log the result
        console.log(log);
    }

# How it works:
it calculates a line between a color and the previous and selects a random point on it, then uses this with the next color to get the next value.
lines are calculated using vector addition and subtraction

[<div align="right">go back to: Test-Cases](https://github.com/derElias/udvide-Server/wiki/Test-Cases)