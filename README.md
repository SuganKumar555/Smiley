# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM

```
<!DOCTYPE html>
<html>
<head>
    <title>Smiley Drawing</title>
    <style>
        body {
            text-align: center;
            background-color: goldenrod;
            font-family: Arial, sans-serif;
        }

        canvas {
            background-color: burlywood;
            border: 2px solid black;
            margin-top: 20px;
        }
    </style>
</head>
<body>

    <h2>Sugan Kumar (26017521)</h2>

    <canvas id="myCanvas" width="400" height="300">
    </canvas>

    <script>
        var canvas = document.getElementById("myCanvas");
        var ctx = canvas.getContext("2d");
        ctx.beginPath();
        ctx.arc(200, 150, 100, 0, 2 * Math.PI);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.strokeStyle = "black";
        ctx.lineWidth = 3;
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(165, 120, 10, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();
        ctx.beginPath();
        ctx.arc(235, 120, 10, 0, 2 * Math.PI);
        ctx.fill();
        ctx.beginPath();
        ctx.arc(200, 155, 50, 0, Math.PI);
        ctx.strokeStyle = "black";
        ctx.lineWidth = 5;
        ctx.stroke();

    </script>

</body>
</html>


```
## OUTPUT

![alt text](<Screenshot (28).png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
