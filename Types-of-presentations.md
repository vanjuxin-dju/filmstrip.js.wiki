# Types of presentations
You can add some other classes to the root div element:

|            Class              |                                               Description                                                 |
|-------------------------------|-----------------------------------------------------------------------------------------------------------|
| `slides-filmstrip`            | Makes your presentation look like a diafilm filmstrip (default if not set).                               |
| `slides-filmstrip-vertical`   | Is used along with `slides-filmstrip` class. Sets up vertical scrolling (default if not set).             |
| `slides-filmstrip-horizontal` | Is used along with `slides-filmstrip` class. Sets up horizontal scrolling.                                |
| `slides-separate`             | Makes your presentation look like a diapositive slideshow.                                                |
| `slides-separate-down`        | Is used along with `slides-separate` class. Sets up an animation direction to down (default if not set).  |
| `slides-separate-up`          | Is used along with `slides-separate` class. Sets up an animation direction to up.                         |
| `slides-separate-left`        | Is used along with `slides-separate` class. Sets up an animation direction to left.                       |
| `slides-separate-right`       | Is used along with `slides-separate` class. Sets up an animation direction to right.                      |

## Examples

Vertical filmstrip (by default):

```
<div class="slides">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

Vertical filmstrip (specified):

```
<div class="slides slides-filmstrip slides-filmstrip-vertical">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

Horizontal filmstrip:

```
<div class="slides slides-filmstrip slides-filmstrip-horizontal">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

Diapositive slideshow with offscreen direction set to down (default for `slides-separate` class):

```
<div class="slides slides-separate">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

Diapositive slideshow with offscreen direction set to left:

```
<div class="slides slides-separate slides-separate-left">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```
