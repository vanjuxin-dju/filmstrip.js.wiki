# Additional features

## Perforations

You can simply add a `show-perforations` class to the root div element (available in full version).

It will decorate your presentation with film perforations provided that your presentation type is a filmstrip and the whole presentation has a specific slide format (not flexible one).

This type of decoration is shown in case there is some free space on the left and right sides (for vertical scrolling) or on the top and the bottom sides (for horizontal scrolling).

**The perforations won't be shown if the presentation type is separate diapositive slideshow or some slides have different formats!**

### Examples

Vertical filmstrip, 4:3 landscape format, this **will** work:

```
<div class="slides slides-filmstrip slides-filmstrip-vertical slide-format-4-3-landscape show-perforations">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

Vertical filmstrip, 4:3 landscape format, the second slide has different format, this **will not** work:

```
<div class="slides slides-filmstrip slides-filmstrip-vertical slide-format-4-3-landscape show-perforations">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    <section class="slide slide-format-16-9-portrait">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

Vertical filmstrip, flexible format, this **will not** work:

```
<div class="slides slides-filmstrip slides-filmstrip-vertical show-perforations">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

Diapositive slideshow with offscreen direction set to down, 16:9 portrait format, this **will not** work:

```
<div class="slides slides-separate slide-format-16-9-portrait show-perforations">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

## Automated slides flipping

You can simply add a `data-switch-after="time in seconds"` attribute either to the root div element or to a specific slide element (available in full version).

It will automate flipping slides in your presentation. 

### Examples

Vertical filmstrip with automated flipping, each slide is shown for 15 seconds:

```
<div class="slides slides-filmstrip slides-filmstrip-vertical" data-switch-after="15">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

Vertical filmstrip with automated flipping, each slide is shown for 15 seconds, but the second slide is shown for 20 seconds:

```
<div class="slides slides-filmstrip slides-filmstrip-vertical" data-switch-after="15">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    <section class="slide" data-switch-after="20">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

Vertical filmstrip without automated flipping, but the second slide will be automatically flipped in 20 seconds:

```
<div class="slides slides-filmstrip slides-filmstrip-vertical">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    <section class="slide" data-switch-after="20">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

## Slideshow loop

You can simply add a `data-loop="loop"` attribute to the root div element.

It will turn your presentation into a continuous slideshow.

This is a nice addition for the automated slide flipping.

### Examples

Vertical filmstrip with loop:

```
<div class="slides slides-filmstrip slides-filmstrip-vertical" data-loop="loop">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

Vertical filmstrip with loop and automated flipping, each slide is shown for 15 seconds:

```
<div class="slides slides-filmstrip slides-filmstrip-vertical" data-loop="loop" data-switch-after="15">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

## Old film style

You can simply add a `show-old-film-style` class to the root div element (available in full version).

It will decorate your presentation with scratches like an old age-worn film provided that your presentation has a specific slide format (not flexible one).

### Examples

Vertical filmstrip, 4:3 landscape format with perforations and worn-out effect:

```
<div class="slides slides-filmstrip slides-filmstrip-vertical slide-format-4-3-landscape show-perforations show-old-film-style">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```