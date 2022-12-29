# Slide content rules and styles

Slide content can contain such tags as:
- `h1` - for main headers. The tag can have `header-huge` class for bigger header.
- `h2` - for subheaders.
- `p` - for paragraphs. The tag can have `p-small` class for smaller text, `p-big` for bigger text, `p-image` for embedding image.
- `img` - for embedding images (can be used under `p` tag with `p-image` class).
- `ul` - for unordered lists. The tag can have `disc-list`, `circle-list`, `square-list`, `triangle-list`, `plus-list`, or `minus-list`, depending on what type of bullet list you need.
- `ol` - for ordered lists. The tag can have `decimal-list`, `upper-roman-list`, `lower-roman-list`, `upper-latin-letters`, or `lower-latin-letters`, depending on what type of ordered list you need.
- `li` - for list items under `ul` and `ol` tags.

`ul` and `ol` tags can have `no-markers` class for list without markers.

All block tags can also have such classes as `text-left`, `text-center`, or `text-right`, depending on how you would like to align your text.

In order to make a picture slide (a full-slide picture with a description), you should put a `p` tag with `p-image` and `full-slide` classes which contains an `img` tag with image, then you should put a `p` tag with a `p-description` class:
```
<section class="slide">
    <div class="slide-content">
        <p class="p-image full-slide"><img src="an_image_url"></p>
        <p class="p-description">This is a description for the image you added.</p>
    </div>
</section>
```

In order to make a comparison slide (a slide with two columns of text), you should add a `two-column` class to `p`, `ul` or `ol` elements, then you should add `column-left` or `column-right` class if you want the elements to be on the left or on the right side correspondingly:
```
<section class="slide">
    <div class="slide-content">
        <h1 class="text-center">Pros and cons</h1>
        <ul class="plus-list two-column column-left">
            <li>one</li>
            <li>two</li>
        </ul>
        <ul class="minus-list two-column column-right">
            <li>three</li>
            <li>four</li>
            <li>five</li>
        </ul>
    </div>
</section>
```