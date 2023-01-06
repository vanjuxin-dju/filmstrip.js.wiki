# Slide formats

There are the following slide formats:

| Format | Class | Description |
|--------|-------|-------------|
| Flexible | `slide-format-flexible` | Your presentation or a specific slide fills the full web view (default for the whole presentation, the class helps a specific slide to revert to defaults). **Not recommended.** |
| 4:3 landscape | `slide-format-4-3-landscape` | Your presentation or a specific slide has 4:3 aspect ratio and a landscape orientation. |
| 16:9 landscape | `slide-format-16-9-landscape` | Your presentation or a specific slide has 16:9 aspect ratio and a landscape orientation. |
| 4:3 portrait | `slide-format-4-3-portrait` | Your presentation or a specific slide has 4:3 aspect ratio and a portrait orientation. |
| 16:9 portrait | `slide-format-16-9-portrait` | Your presentation or a specific slide has 16:9 aspect ratio and a portrait orientation. |
| Square | `slide-format-square` | Your presentation or a specific slide has a square form. |

These classes can be added either to the root div element (`<div class="slides">`) or to a specific slide element (`<section class="slide">`).

**It is highly recommended to specify a slide format and not to use flexible one.**

Examples:

Vertical filmstrip (by default), all slides with 4:3 landscape format:

```
<div class="slides slide-format-4-3-landscape">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    ...
</div>
```

Diapositive slideshow with offscreen direction set to left, all slides with square format, the second slide with 4:3 landscape format:

```
<div class="slides slides-separate slides-separate-left slide-format-square">
    <section class="slide">
        <div class="slide-content">
            <h1>Welcome to Filmstrip.js</h1>
        </div>
    </section>
    <section class="slide slide-format-4-3-landscape">
        <div class="slide-content">
            <h1>Slide 2</h1>
        </div>
    </section>
    ...
</div>
```
