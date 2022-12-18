# Filmstrip.js

Filmstrip.js is a front-end library, which allows you to create beautiful presentations in a style of filmstrips (diafilms) or diapositive slideshows.

In order to use the library properly, you should create html file with the following structure:
```
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
        <title>Presentation title</title>
        <link rel="stylesheet" type="text/css" href="filmstrip.css">
    </head>
    <body class="filmstrip">
        <div class="slides">
            <section class="slide">
                <div class="slide-content">
                    <h1>Welcome to Filmstrip.js</h1>
                </div>
            </section>
            <section class="slide">
                <div class="slide-content">
                    <h1>Slide 2</h1>
                </div>
            </section>
        </div>
        <script src="filmstrip.js"></script>
    </body>
</html>
```

Explanations:
- `body` tag **must** have a `filmstrip` class, which applies styles to the whole document.
- `<div class="slides">` element **must** be a direct child of the `body` tag (the tag will be referred to as the "root div element").
- The root div element **must** have direct `<section class="slide">` children (the tag will be referred to as the "slide element" or simply "slide"). The root div element can have as many slides as you need.
- `<div class="slide-content">` element **must** be a child to each slide element (the tag will be referred to as the "slide content").