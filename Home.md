Welcome to the gload.js wiki!

You will learn quickly how to use all the features handled by gload.js.

**Note that this is the first version, many things are supposed to change in future versions.**

## 1) including gload.js to your app

You need to include the script "gload-min.js" to your app :

```javascript
<script src="gload-min.js"></script>
```

**It is recommended to include gload-min.js and your code that use it AFTER the body section.**

## 2) Using gload.js

Now we can use gload.js. Let's start by initializing a progressBar object : 

```javascript
var myLoading = new progressBar(width, height, background, fill);
```

You need to tell the width, height, background color and fill color of your loading bar.

**This is the most basic-styled progress bar you can make. Don't panic : you will be able soon to put borders, and textures to your loading bar ! Cool, uh ?**

## 3) Do you already have a canvas on your webpage ?
**By default, gload will create a canvas element to display the loading bar.**

If your website already uses a canvas element (e.g. for a game) then gload.js will use it to preserve time and memory. 

gload.js will not create a canvas element in this case.

If your website already uses canvas, you need to inform which canvas element will be used to display the loading bar : 

```javascript
myLoading.setCanvas(canvas, x, y);
```

**canvas** is the javascript variable that represents the canvas element. (var foo = document.getElementById(myCanvas))

**x & y** are the position of the loading bar on your canvas.

You will have to draw the loading bar during your drawing update function, for example : 

```javascript
setInterval(function() {

ctx.clearRect(0, 0, canvas.width, canvas.height);

//Draw anything you want...

myLoading.draw();

//Draw anything you want...

},

fps);
```

Do not forget to clear your canvas, .draw() function does not clear it for you.

## 4) Adding files to load
The next thing to do is to tell to gload.js *"Hey, I want to load this file, this one, this one too..."*

gload will load your objects. That means you need to declare your objects like that : 

```javascript
var myImage = new Image()
//or
var myAudio = new Audio()
```

Then you will give your objects to gload.js, with giving the path of the file : 

```javascript
myLoading.addFileToLoad(myImage, path, size)
```

**path** is the path (relative or not) to the file.

**size** is the size of the file in kb. (gload.js needs this information to prepare proportional loading chunks, so that a  1Gb file not represents same distance as 100Mb file in the loading bar.

## 5) Tell gload.js to start everything

When you are ready to start loading the files, just do : 
```javascript
myLoading.start()
```

**You should now see a loading bar (be sure to call drawing if you use your own canvas) !**

**When loading is finished, you can now use your objects that you declared !**

### You now know how to use the basics of **gload.js**. Now let's get deeper by learning new cool things to customize our loading bar !

## A border on your loading bar

If you want your loading bar to have a border of a specific color, you just have to call : 

```javascript
myLoading.setBorder(width, color)
```

**width** is the width in pixel of the border.

**color** is the color (string) of the border.

## Change the colors of your loading bar

If you wish to change the colors of your loading bar, it is possible. 

```javascript
myLoading.setColors(backgroudColor, fillColor);
```

## Textures for you

You know how to set colors to your bar. But what if you want to put textures on your loading bar ? 

To set the texture of the fill bar : 

```javascript
myLoading.setFillImage(path);
```

To set the texture of the background of the loading bar : 

```javascript
myLoading.setBackgroundImage(path);
```

## Destroying loading bar after loading

By default, when loading is finished, the canvas containing the loading bar is removed instantly. Even if the loading bar was displayed in your canvas. Nah, just kiddin' ! :yum: Canvas will be destroyed only if it has been created by gload.js.

But it can be useful to set an amount of time before making the canvas disappear. If you want to display the loading bar 1 second after the loading has been finished, just call : 

```javascript
myLoading.setCloseTime(1000)
```

*Time parameter must be in milliseconds.*

**If you tell gload.js to create his own canvas (if you do not use your own), very fast loadings will generate very fast loadings bars (< 1 frame) and canvas will be destroyed just after. So for fast loadings don't forget to put a momentum to avoid ugly effects of flashing or invisible bars.**

### Have fun with gload.js !