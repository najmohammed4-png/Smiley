# Ex07 Smiley Drawing using HTML5 Canvas
## Date:9-12-2026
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
~~~~
<!DOCTYPE html>
<html>
<body>

  <canvas id="face" width="300" height="300"></canvas>

  <script>
    let ctx = face.getContext("2d");

    // 1. Yellow face
    ctx.beginPath();
    ctx.arc(150, 150, 100, 0, 6.28);
    ctx.fillStyle = "yellow";
    ctx.fill();
    ctx.stroke();

    // 2. Left eye (full black)
    ctx.beginPath();
    ctx.arc(115, 120, 12, 0, 6.28);
    ctx.fillStyle = "black";
    ctx.fill();

    // 3. Right eye (full black)
    ctx.beginPath();
    ctx.arc(185, 120, 12, 0, 6.28);
    ctx.fill();

    // 4. Smile
    ctx.beginPath();
    ctx.arc(150, 160, 55, 0, 3.14);
    ctx.stroke();
  </script>

</body>
</html>
~~~~


## OUTPUT

<img width="1917" height="1031" alt="image" src="https://github.com/user-attachments/assets/b0a72834-10c5-4539-9831-d008621e38cc" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
