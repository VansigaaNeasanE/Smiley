# Ex07 Smiley Drawing using HTML5 Canvas

## Date:07-12-2026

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
smiley.html

{% load static%}

<html>
<head>
    <title>Smiley Face</title>
    <link rel="stylesheet" href="{% static 'smileyapp/smiley.css' %}">
</head>

<body>

    <div class="face">

        <div class="eyes">
            <div class="eye">
                <div class="pupil"></div>
            </div>

            <div class="eye">
                <div class="pupil"></div>
            </div>
        </div>

        <div class="mouth"></div>

    </div>
    <h2>Vansigaa Neasan E</h2>

</body>
</html>

smiley.css

body {
    background-color: lightgray;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

.face {
    width: 450px;
    height: 450px;
    background-color: yellow;
    border: 2px solid black;
    border-radius: 50%;
    position: relative;
}

.eyes {
    display: flex;
    justify-content: center;
    gap: 65px;
    margin-top: 140px;
}

.eye {
    width: 95px;
    height: 60px;
    background-color: white;
    border: 2px solid black;
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
}

.pupil {
    width: 35px;
    height: 35px;
    background-color: black;
    border-radius: 50%;
}

.mouth {
    width: 245px;
    height: 75px;
    background-color: red;
    border: 2px solid black;
    border-radius: 0 0 50% 50%;
    margin: 90px auto 0;
}
```


## OUTPUT
webpage:
![alt text](image.png)

serverside:
![alt text](image-1.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
