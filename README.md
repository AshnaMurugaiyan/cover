# Ex.06 Book Front Cover Page Design
## Date:
20/12/2025

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```
<!DOCTYPE html>
<html>
<head>
    <title>Book Cover</title>
<style>
body, html {
    margin: 0;
    padding: 0;
    height: 100%;
    font-family: 'Georgia', serif;
}

.cover {
    position: relative;
    width: 100%;
    height: 100vh;
    background-color: #000;
    overflow: hidden;
}

.bg-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    opacity: 0.7;
    position: absolute;
    top: 0;
    left: 0;
    z-index: 0;
}

.content {
    position: relative;
    z-index: 1;
    color: white;
    text-align: center;
    padding-top: 10%;
}

.title {
    font-size: 3.5em;
    margin-bottom: 10px;
    color: #eadcdc;
    text-shadow: 2px 2px 8px #060606;
}

.subtitle {
    font-size: 1.8em;
    margin-bottom: 30px;
    color: #f92499;
    text-shadow: #000;
}

.author {
    font-size: 1.2em;
    font-style: italic;
    color: #aaa;
}

</style>
</head>
<body>
    <div class="cover">
        <img src="frontcover.jpeg" class="bg-img" alt="Background">
        <div class="content">
            <h1 class="title">too<br>GOOD<br>to be<br>TRUE</h1>
            <h3 class="subtitle">fairy-tale love and unsettling reality</h3>
            <div class="author">by Prajakta koli </div>
        </div>
    </div>
</body>
</html>
```


## OUTPUT:
![alt text](<Screenshot 2025-12-28 180006.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
