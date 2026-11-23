# Slideshow

The Slideshow component is fully responsive and supports touch and swipe navigation as well as mouse drag for desktops. When swiping between slides, the animation literally sticks at your fingertips or mouse cursor. It accelerates to keep up with your pace when you click through the previous and next navigation. All animations are hardware accelerated for a smoother performance.

## Usage

To apply this component, add the `data-z-slideshow` attribute to a container element and create a list of slides with the `.z-slideshow-items` class.

Add an image in the background of each slide using the `data-z-cover` attribute from the [Cover component](/docs/latest/kit/cover).

```html
<div data-z-slideshow>
  <div class="z-slideshow-items">
    <div>
      <img src="" alt="" data-z-cover />
    </div>
  </div>
</div>
```

```html
<div
  class="z-visible-toggle z-position-relative"
  tabindex="-1"
  data-z-slideshow
>
  <div class="z-slideshow-items">
    <div>
      <img src="/images/photo.jpg" alt="" data-z-cover />
    </div>
    <div>
      <img src="/images/dark.jpg" alt="" data-z-cover />
    </div>
    <div>
      <img src="/images/light.jpg" alt="" data-z-cover />
    </div>
  </div>

  <a
    class="z-hidden-hover z-position-center-left z-position-small"
    href
    data-z-slidenav-previous
    data-z-slideshow-item="previous"
  ></a>
  <a
    class="z-hidden-hover z-position-center-right z-position-small"
    href
    data-z-slidenav-next
    data-z-slideshow-item="next"
  ></a>
</div>
```

<span class="z-label z-label-primary">Note</span> To lazy load images in the
slides, use the `loading="lazy"` attribute. The Slideshow will automatically
remove the attribute from images in adjacent slides.

## Animations

By default, the slideshow uses a `slide` animation. You can set the `animation` option to use a different animation. Possible values are as follows:

| Animation | Description                        |
| --------- | ---------------------------------- |
| `slide`   | Slides slide in side by side.      |
| `fade`    | Slides fade in.                    |
| `scale`   | Slides are scaled up and fade out. |
| `pull`    | Slides are pulled from the deck.   |
| `push`    | Slides are pushed to the deck.     |

```html
<div data-z-slideshow="animation: fade">
  <!-- ... -->
</div>
```

```html
<div
  class="display-grid grid-cols gap md:grid-cols"
  style="--grid-cols: 1; --gap: 4; --md-grid-cols: 2"
>
  <div>
    <div class="z-h3 mb" style="--mb: 4">Slide</div>

    <div
      class="z-visible-toggle z-position-relative"
      tabindex="-1"
      data-z-slideshow
    >
      <div class="z-slideshow-items">
        <div>
          <img src="/images/photo.jpg" alt="" data-z-cover />
        </div>
        <div>
          <img src="/images/dark.jpg" alt="" data-z-cover />
        </div>
        <div>
          <img src="/images/light.jpg" alt="" data-z-cover />
        </div>
      </div>

      <a
        class="z-hidden-hover z-position-center-left z-position-small"
        href
        data-z-slidenav-previous
        data-z-slideshow-item="previous"
      ></a>
      <a
        class="z-hidden-hover z-position-center-right z-position-small"
        href
        data-z-slidenav-next
        data-z-slideshow-item="next"
      ></a>
    </div>
  </div>
  <div>
    <div class="z-h3 mb" style="--mb: 4">Fade</div>

    <div
      class="z-visible-toggle z-position-relative"
      tabindex="-1"
      data-z-slideshow="animation: fade"
    >
      <div class="z-slideshow-items">
        <div>
          <img src="/images/photo.jpg" alt="" data-z-cover />
        </div>
        <div>
          <img src="/images/dark.jpg" alt="" data-z-cover />
        </div>
        <div>
          <img src="/images/light.jpg" alt="" data-z-cover />
        </div>
      </div>

      <a
        class="z-hidden-hover z-position-center-left z-position-small"
        href
        data-z-slidenav-previous
        data-z-slideshow-item="previous"
      ></a>
      <a
        class="z-hidden-hover z-position-center-right z-position-small"
        href
        data-z-slidenav-next
        data-z-slideshow-item="next"
      ></a>
    </div>
  </div>
  <div>
    <div class="z-h3 my" style="--my: 4">Scale</div>

    <div
      class="z-visible-toggle z-position-relative"
      tabindex="-1"
      data-z-slideshow="animation: scale"
    >
      <div class="z-slideshow-items">
        <div>
          <img src="/images/photo.jpg" alt="" data-z-cover />
        </div>
        <div>
          <img src="/images/dark.jpg" alt="" data-z-cover />
        </div>
        <div>
          <img src="/images/light.jpg" alt="" data-z-cover />
        </div>
      </div>

      <a
        class="z-hidden-hover z-position-center-left z-position-small"
        href
        data-z-slidenav-previous
        data-z-slideshow-item="previous"
      ></a>
      <a
        class="z-hidden-hover z-position-center-right z-position-small"
        href
        data-z-slidenav-next
        data-z-slideshow-item="next"
      ></a>
    </div>
  </div>
  <div>
    <div class="z-h3 my" style="--my: 4">Pull</div>

    <div
      class="z-visible-toggle z-position-relative"
      tabindex="-1"
      data-z-slideshow="animation: pull"
    >
      <div class="z-slideshow-items">
        <div>
          <img src="/images/photo.jpg" alt="" data-z-cover />
        </div>
        <div>
          <img src="/images/dark.jpg" alt="" data-z-cover />
        </div>
        <div>
          <img src="/images/light.jpg" alt="" data-z-cover />
        </div>
      </div>

      <a
        class="z-hidden-hover z-position-center-left z-position-small"
        href
        data-z-slidenav-previous
        data-z-slideshow-item="previous"
      ></a>
      <a
        class="z-hidden-hover z-position-center-right z-position-small"
        href
        data-z-slidenav-next
        data-z-slideshow-item="next"
      ></a>
    </div>
  </div>
  <div>
    <div class="z-h3 my" style="--my: 4">Push</div>

    <div
      class="z-visible-toggle z-position-relative"
      tabindex="-1"
      data-z-slideshow="animation: push"
    >
      <div class="z-slideshow-items">
        <div>
          <img src="/images/photo.jpg" alt="" data-z-cover />
        </div>
        <div>
          <img src="/images/dark.jpg" alt="" data-z-cover />
        </div>
        <div>
          <img src="/images/light.jpg" alt="" data-z-cover />
        </div>
      </div>

      <a
        class="z-hidden-hover z-position-center-left z-position-small"
        href
        data-z-slidenav-previous
        z-slideshow-item="previous"
      ></a>
      <a
        class="z-hidden-hover z-position-center-right z-position-small"
        href
        data-z-slidenav-next
        data-z-slideshow-item="next"
      ></a>
    </div>
  </div>
</div>
```

## Autoplay

To activate autoplay, just add the `autoplay: true` option to the attribute. You can also set the interval in milliseconds between switching slides using `autoplay-interval: 6000`. To pause autoplay when hovering the slideshow, use `pause-on-hover: true`.

```html
<div data-z-slideshow="autoplay: true">
  <!-- ... -->
</div>
```

## Infinite Scrolling

By default, infinite scrolling is enabled. To disable this behavior, just add the `finite: true` option to the attribute.

```html
<div data-z-slideshow="finite: true">
  <!-- ... -->
</div>
```

## Ratio

The slideshow always takes up the full width of its parent container. The height adapts according to the defined ratio. To change the default ratio of 16:9, just add the `ratio` option to the attribute. It's recommended to use the same ratio as the background images. For example, just use their width and height, like `1600:1200`.

```html
<div data-z-slideshow="ratio: 7:3">
  <!-- ... -->
</div>
```

```html
<div
  class="z-visible-toggle z-position-relative"
  tabindex="-1"
  data-z-slideshow="ratio: 7:3; animation: push"
>
  <div class="z-slideshow-items">
    <div>
      <img src="/images/photo.jpg" alt="" data-z-cover />
    </div>
    <div>
      <img src="/images/dark.jpg" alt="" data-z-cover />
    </div>
    <div>
      <img src="/images/light.jpg" alt="" data-z-cover />
    </div>
  </div>

  <a
    class="z-hidden-hover z-position-center-left z-position-small"
    href
    data-z-slidenav-previous
    data-z-slideshow-item="previous"
  ></a>
  <a
    class="z-hidden-hover z-position-center-right z-position-small"
    href
    data-z-slidenav-next
    data-z-slideshow-item="next"
  ></a>
</div>
```

## Min/Max height

By default, the slideshow height adopts the defined ratio. A minimum or maximum height can be set using the `min-height` and `max-height` options.

```html
<div data-z-slideshow="min-height: 300; max-height: 600">
  <!-- ... -->
</div>
```

```html
<div
  class="z-visible-toggle z-position-relative"
  tabindex="-1"
  data-z-slideshow="min-height: 300; max-height: 600; animation: push"
>
  <div class="z-slideshow-items">
    <div>
      <img src="/images/photo.jpg" alt="" data-z-cover />
    </div>
    <div>
      <img src="/images/dark.jpg" alt="" data-z-cover />
    </div>
    <div>
      <img src="/images/light.jpg" alt="" data-z-cover />
    </div>
  </div>

  <a
    class="z-hidden-hover z-position-center-left z-position-small"
    href
    data-z-slidenav-previous
    data-z-slideshow-item="previous"
  ></a>
  <a
    class="z-hidden-hover z-position-center-right z-position-small"
    href
    data-z-slidenav-next
    data-z-slideshow-item="next"
  ></a>
</div>
```

## Navigation

To navigate through your slides, just use the `data-z-slideshow-item` attribute. To target the slides, set the attribute of every nav item to the index number of the respective slideshow item. The elements with the `data-z-slideshow-item` attribute need to be inside the `data-z-slideshow` container. Setting the attribute to `next` and `previous` will switch to the adjacent slides.

```html
<div data-z-slideshow>
  <div class="z-slideshow-items">
    <!-- ... -->
  </div>

  <a href data-z-slideshow-item="previous">
    <!-- ... -->
  </a>
  <a href data-z-slideshow-item="next">
    <!-- ... -->
  </a>

  <ul>
    <li data-z-slideshow-item="0">
      <a href>
        <!-- ... -->
      </a>
    </li>
    <li data-z-slideshow-item="1">
      <a href>
        <!-- ... -->
      </a>
    </li>
    <li data-z-slideshow-item="2">
      <a href>
        <!-- ... -->
      </a>
    </li>
  </ul>
</div>
```

The flexibility of the Slideshow component allows you to use any of the other UIkit components to navigate through items. For example the [Slidenav](/docs/latest/kit/slidenav), [Dotnav](/docs/latest/kit/dotnav) and [Thumbnav](/docs/latest/kit/thumbnav) components can be used to style the slideshow navigations.

If there is no item specific content in the navigation items, you can also add the `.z-slideshow-nav` class instead of adding navigation items manually. It will generate its items automatically using `<li><a href></a></li>` as markup. This is a useful shortcut when using the [Dotnav](/docs/latest/kit/dotnav).

```html
<div data-z-slideshow>
  <div class="z-slideshow-items">
    <!-- ... -->
  </div>

  <ul class="z-slideshow-nav z-dotnav"></ul>
</div>
```

```html
<div data-z-slideshow="animation: push">
  <div class="z-visible-toggle z-position-relative" tabindex="-1">
    <div class="z-slideshow-items">
      <div>
        <img src="/images/photo.jpg" alt="" data-z-cover />
      </div>
      <div>
        <img src="/images/dark.jpg" alt="" data-z-cover />
      </div>
      <div>
        <img src="/images/light.jpg" alt="" data-z-cover />
      </div>
    </div>

    <a
      class="z-hidden-hover z-position-center-left z-position-small"
      href
      data-z-slidenav-previous
      data-z-slideshow-item="previous"
    ></a>
    <a
      class="z-hidden-hover z-position-center-right z-position-small"
      href
      data-z-slidenav-next
      data-z-slideshow-item="next"
    ></a>
  </div>

  <ul class="z-slideshow-nav z-dotnav mt justify-center" style="--mt: 4"></ul>
</div>
```

## Parallax animation

Instead of a step-by-step animation using navigation controls, the slideshow can use a stepless parallax animation based on its scroll position in the viewport. Just add `parallax: true` to the attribute. If a navigation is set in the markup it won't be clickable but it will get the active state of the current slide.

```html
<div data-z-slideshow="parallax: true">
  <!-- ... -->
</div>
```

```html
<div z-slideshow="animation: push; parallax: true;">
  <div class="z-slideshow-items">
    <div>
      <img src="/images/photo.jpg" alt="" data-z-cover />
    </div>
    <div>
      <img src="/images/dark.jpg" alt="" data-z-cover />
    </div>
    <div>
      <img src="/images/light.jpg" alt="" data-z-cover />
    </div>
  </div>

  <ul class="z-slideshow-nav z-dotnav mt justify-center" style="--mt: 4"></ul>
</div>
```

To adjust the parallax duration, set the `parallax-start` and `parallax-end` options. The `parallax-start` option defines when the animation starts. The default value of `0` means that the slideshow's top border and viewport's bottom border intersect. The `end` option defines when the animation ends. The default value of `0` means that the slideshow's bottom border and the viewport's top border intersect. Values can be set in any dimension units, namely `vh`, `%` and `px`. The `%` unit relates to the slideshow's height. Both options allow basic mathematics operands, `+` and `-`.

```html
<div
  data-z-slideshow="parallax: true; parallax-start: 100%; parallax-end: 100%;"
>
  <!-- ... -->
</div>
```

```html
<div
  data-z-slideshow="animation: push; parallax: true; parallax-start: 100%; parallax-end: 100%;"
>
  <div class="z-slideshow-items">
    <div>
      <img src="/images/photo.jpg" alt="" data-z-cover />
    </div>
    <div>
      <img src="/images/dark.jpg" alt="" data-z-cover />
    </div>
    <div>
      <img src="/images/light.jpg" alt="" data-z-cover />
    </div>
  </div>

  <ul class="z-slideshow-nav z-dotnav mt justify-center" style="--mt: 4"></ul>
</div>
```

## Videos

The slideshow is not restricted to images. Other media, like videos, can be positioned in the background of each slide using the `data-z-cover` attribute from the [Cover component](/docs/latest/kit/cover). Videos are muted, and play automatically. The video will pause whenever it's not visible, and resume once it becomes visible again.

```html
<div data-z-slideshow>
  <div class="z-slideshow-items">
    <div>
      <video src="" autoplay loop muted playsinline z-cover></video>
    </div>
    <div>
      <iframe src="" data-z-cover></iframe>
    </div>
  </div>
</div>
```

```html
<div
  class="z-visible-toggle z-position-relative"
  tabindex="-1"
  data-z-slideshow="animation: push"
>
  <div class="z-slideshow-items">
    <div>
      <img src="/images/photo.jpg" alt="" data-z-cover />
    </div>
    <div>
      <video
        src="https://yootheme.com/site/images/media/yootheme-pro.mp4"
        loop
        muted
        playsinline
        data-z-cover
      ></video>
    </div>
    <div>
      <iframe
        src="https://www.youtube-nocookie.com/embed/c2pz2mlSfXA?autoplay=1&amp;controls=0&amp;showinfo=0&amp;rel=0&amp;loop=1&amp;modestbranding=1&amp;wmode=transparent&amp;playsinline=1"
        width="1920"
        height="1080"
        allowfullscreen
        data-z-cover
      ></iframe>
    </div>
  </div>

  <a
    class="z-hidden-hover z-position-center-left z-position-small"
    href
    data-z-slidenav-previous
    data-z-slideshow-item="previous"
  ></a>
  <a
    class="z-hidden-hover z-position-center-right z-position-small"
    href
    data-z-slidenav-next
    data-z-slideshow-item="next"
  ></a>
</div>
```

## Ken Burns effect

To add a simple Ken Burns effect, wrap the image with a `div` and add the `.z-position-cover` and `.z-animation-kenburns` classes. You can also apply the `.z-animation-reverse` or one of the `.z-transform-origin-*` classes to modify the effect.

```html
<div data-z-slideshow>
  <div class="z-slideshow-items">
    <div>
      <div
        class="z-animation-kenburns z-animation-reverse z-position-cover z-transform-origin-center-left"
      >
        <img src="" alt="" data-z-cover />
      </div>
    </div>
  </div>
</div>
```

```html
<div
  class="z-visible-toggle z-position-relative"
  tabindex="-1"
  data-z-slideshow="animation: push"
>
  <div class="z-slideshow-items">
    <div>
      <div
        class="z-animation-kenburns z-animation-reverse z-position-cover z-transform-origin-center-left"
      >
        <img src="/images/photo.jpg" alt="" data-z-cover />
      </div>
    </div>
    <div>
      <div
        class="z-animation-kenburns z-animation-reverse z-position-cover z-transform-origin-top-right"
      >
        <img src="/images/dark.jpg" alt="" data-z-cover />
      </div>
    </div>
    <div>
      <div
        class="z-animation-kenburns z-animation-reverse z-position-cover z-transform-origin-bottom-left"
      >
        <img src="/images/light.jpg" alt="" data-z-cover />
      </div>
    </div>
  </div>

  <a
    class="z-hidden-hover z-position-center-left z-position-small"
    href
    data-z-slidenav-previous
    data-z-slideshow-item="previous"
  ></a>
  <a
    class="z-hidden-hover z-position-center-right z-position-small"
    href
    data-z-slidenav-next
    data-z-slideshow-item="next"
  ></a>
</div>
```

## Content overlays

Add content overlays using the [Position component](/docs/latest/kit/position). It allows you to place the content anywhere inside the slide.

```html
<div data-z-slideshow>
  <div class="z-slideshow-items">
    <div>
      <img src="" alt="" data-z-cover />
      <div class="z-position-center z-position-small">
        <!-- The content goes here -->
      </div>
    </div>
  </div>
</div>
```

```html
<div
  class="z-visible-toggle z-position-relative"
  tabindex="-1"
  data-z-slideshow="animation: push"
>
  <div class="z-slideshow-items">
    <div>
      <img src="/images/photo.jpg" alt="" data-z-cover />
      <div
        class="z-position-center z-position-small text-center color"
        style="--color: var(--color-white)"
      >
        <h3 class="z-h3">Center</h3>
        <p class="mt" style="--mt: 4">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit.
        </p>
      </div>
    </div>
    <div>
      <img src="/images/dark.jpg" alt="" data-z-cover />
      <div
        class="z-position-bottom z-position-md py text-center color"
        style="--py: 4; --color: var(--color-white)"
      >
        <h3 class="z-h3">Bottom</h3>
        <p class="mt" style="--mt: 4">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit.
        </p>
      </div>
    </div>
    <div>
      <img src="/images/light.jpg" alt="" data-z-cover />
      <div
        class="z-position-bottom bg/o py text-center color"
        style="
          --bg: var(--color-black);
          --bg-o: 80%;
          --py: 4;
          --color: var(--color-white);
        "
      >
        <h3 class="z-h3">Overlay Bottom</h3>
        <p class="mt" style="--mt: 4">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit.
        </p>
      </div>
    </div>
    <div>
      <img src="/images/dark.jpg" alt="" data-z-cover />
      <div class="z-position-bottom-right z-position-small bg/o p" style="--bg: var(--color-white); --bg-o: 80%; --p: 4">
        <h3 class="z-h3">Overlay Bottom Right</h3>
        <p class="mt" style="--mt: 4">Lorem ipsum dolor sit amet.</p>
      </div>
    </div>
  </div>

  <div class="z-light">
    <a
      class="z-hidden-hover z-position-center-left z-position-small"
      href
      data-z-slidenav-previous
      data-z-slideshow-item="previous"
    ></a>
    <a
      class="z-hidden-hover z-position-center-right z-position-small"
      href
      data-z-slidenav-next
      data-z-slideshow-item="next"
    ></a>
  </div>
</div>
```

## Content parallax

Add the `data-z-slideshow-parallax` attribute to any element inside the slides to animate it together with the slideshow animation. Add an option with the desired animation values for each CSS property you want to animate. Define at least one start and end value. It can be done by passing two values separated by a comma.

This functionality is inherited from the [Parallax component](/docs/latest/kit/parallax), and it allows animating CSS properties depending on the scroll position of the slideshow animation. Take a look at the [possible properties](/docs/latest/kit/parallax#usage) that can be animated.

```html
<div data-z-slideshow>
  <div class="z-slideshow-items">
    <div>
      <img src="" alt="" data-z-cover />
      <div class="z-position-center z-position-small">
        <div data-z-slideshow-parallax="x: 100,-100">
          <!-- The content goes here -->
        </div>
      </div>
    </div>
  </div>
</div>
```

In the example above, the content will start at `100` and animate halfway to `0` while the slide moves in. When the slide starts again to move out, the content will continue to animate to `-100`. This works because the start and end values have the same distance. For different distances, three values are needed: _Start_ (Slide animates in), _Middle_ (Slide is centered), _End_ (Slide animates out).

```html
<div data-z-slideshow-parallax="x: 300,0,-100">
  <!-- ... -->
</div>
```

The next example defines different in and out animations. The content slides in by moving from `100` to `0` and fades out from `1` to `0`.

```html
<div data-z-slideshow-parallax="x: 100,0,0; opacity: 1,1,0">
  <!-- ... -->
</div>
```

```html
<div
  class="z-visible-toggle z-position-relative"
  tabindex="-1"
  data-z-slideshow="animation: push"
>
  <div class="z-slideshow-items">
    <div>
      <img src="/images/photo.jpg" alt="" data-z-cover />
      <div
        class="z-position-center z-position-small text-center color"
        style="--color: var(--color-white)"
      >
        <h3 class="z-h3" data-z-slideshow-parallax="x: 100,-100">Heading</h3>
        <p class="mt" style="--mt: 4" data-z-slideshow-parallax="x: 200,-200">
          Lorem ipsum dolor sit amet.
        </p>
      </div>
    </div>
    <div>
      <img src="/images/dark.jpg" alt="" data-z-cover />
      <div
        class="z-position-center z-position-small text-center color"
        style="--color: var(--color-white)"
      >
        <h3 class="z-h3" data-z-slideshow-parallax="x: 100,-100">Heading</h3>
        <p class="mt" style="--mt: 4" data-z-slideshow-parallax="x: 200,-200">
          Lorem ipsum dolor sit amet.
        </p>
      </div>
    </div>
    <div>
      <img src="/images/light.jpg" alt="" data-z-cover />
      <div
        class="z-position-center z-position-small text-center color"
        style="--color: var(--color-white)"
      >
        <h3 class="z-h3" data-z-slideshow-parallax="y: -50,0,0; opacity: 1,1,0">
          Heading
        </h3>
        <p
          class="mt"
          style="--mt: 4"
          data-z-slideshow-parallax="y: 50,0,0; opacity: 1,1,0"
        >
          Lorem ipsum dolor sit amet.
        </p>
      </div>
    </div>
  </div>

  <a
    class="z-hidden-hover z-position-center-left z-position-small"
    href
    data-z-slidenav-previous
    data-z-slideshow-item="previous"
  ></a>
  <a
    class="z-hidden-hover z-position-center-right z-position-small"
    href
    data-z-slidenav-next
    data-z-slideshow-item="next"
  ></a>
</div>
```

### Advanced effects

The parallax attribute can be used to add additional effects to the slideshow animations. In the following example the `push` animation is extended by dimming out and scaling down the image when it's sliding out.

```html
<div data-z-slideshow="animation: push">
  <div class="z-slideshow-items">
    <div>
      <div
        class="z-position-cover"
        data-z-slideshow-parallax="scale: 1.2,1.2,1"
      >
        <img src="" alt="" data-z-cover />
      </div>
      <div
        class="z-position-cover"
        data-z-slideshow-parallax="opacity: 0,0,0.2; backgroundColor: #000,#000"
      ></div>
    </div>
  </div>
</div>
```

```html
<div
  class="z-visible-toggle z-position-relative"
  tabindex="-1"
  data-z-slideshow="animation: push"
>
  <div class="z-slideshow-items">
    <div>
      <div
        class="z-position-cover"
        data-z-slideshow-parallax="scale: 1.2,1.2,1"
      >
        <img src="/images/photo.jpg" alt="" data-z-cover />
      </div>
      <div
        class="z-position-cover"
        data-z-slideshow-parallax="opacity: 0,0,0.2; backgroundColor: #000,#000"
      ></div>
      <div
        class="z-position-center z-position-md text-center color"
        style="--color: var(--color-white)"
      >
        <div z-slideshow-parallax="scale: 1,1,0.8">
          <h3 class="z-h3" data-z-slideshow-parallax="x: 200,0,0">Heading</h3>
          <p class="mt" style="--mt: 4" data-z-slideshow-parallax="x: 400,0,0;">
            Lorem ipsum dolor sit amet.
          </p>
        </div>
      </div>
    </div>
    <div>
      <div
        class="z-position-cover"
        data-z-slideshow-parallax="scale: 1.2,1.2,1"
      >
        <img src="/images/dark.jpg" alt="" data-z-cover />
      </div>
      <div
        class="z-position-cover"
        data-z-slideshow-parallax="opacity: 0,0,0.2; backgroundColor: #000,#000"
      ></div>
      <div
        class="z-position-center z-position-md text-center color"
        style="--color: var(--color-white)"
      >
        <div z-slideshow-parallax="scale: 1,1,0.8">
          <h3 class="z-h3" data-z-slideshow-parallax="x: 200,0,0">Heading</h3>
          <p class="mt" style="--mt: 4" data-z-slideshow-parallax="x: 400,0,0;">
            Lorem ipsum dolor sit amet.
          </p>
        </div>
      </div>
    </div>
    <div>
      <div
        class="z-position-cover"
        data-z-slideshow-parallax="scale: 1.2,1.2,1"
      >
        <img src="/images/light.jpg" alt="" data-z-cover />
      </div>
      <div
        class="z-position-cover"
        data-z-slideshow-parallax="opacity: 0,0,0.2; backgroundColor: #000,#000"
      ></div>
      <div
        class="z-position-center z-position-md text-center color"
        style="--color: var(--color-white)"
      >
        <div z-slideshow-parallax="scale: 1,1,0.8">
          <h3 class="z-h3" data-z-slideshow-parallax="x: 200,0,0">Heading</h3>
          <p class="mt" style="--mt: 4" data-z-slideshow-parallax="x: 400,0,0;">
            Lorem ipsum dolor sit amet.
          </p>
        </div>
      </div>
    </div>
  </div>

  <a
    class="z-hidden-hover z-position-center-left z-position-small"
    href
    data-z-slidenav-previous
    data-z-slideshow-item="previous"
  ></a>
  <a
    class="z-hidden-hover z-position-center-right z-position-small"
    href
    data-z-slidenav-next
    data-z-slideshow-item="next"
  ></a>
</div>
```

## Content transitions

Transition classes from the [Transition component](/docs/latest/kit/transition) are triggered automatically inside slides. Contrary to the parallax effect, transitions are not attached to the slideshow animation and start playing independently after the slideshow animation.

```html
<div data-z-slideshow>
  <div class="z-slideshow-items">
    <div>
      <img src="" alt="" data-z-cover />
      <div class="z-position-bottom z-position-small">
        <div class="z-transition-slide-bottom">
          <!-- The content goes here -->
        </div>
      </div>
    </div>
  </div>
</div>
```

```html
<div
  class="z-visible-toggle z-position-relative"
  tabindex="-1"
  data-z-slideshow="animation: fade"
>
  <div class="z-slideshow-items">
    <div>
      <img src="/images/photo.jpg" alt="" data-z-cover />
      <div
        class="z-position-bottom z-transition-slide-bottom bg/o py text-center color"
        style="--bg: var(--color-black); --bg-o: 80%; --py: 4; --color: var(--color-white)"
      >
        <h3 class="z-h3">Bottom</h3>
        <p class="mt" style="--mt: 4">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit.
        </p>
      </div>
    </div>
    <div>
      <img src="/images/dark.jpg" alt="" data-z-cover />
      <div
        class="z-position-bottom z-transition-slide-bottom bg/o py text-center color"
        style="--bg: var(--color-black); --bg-o: 80%; --py: 4; --color: var(--color-white)"
      >
        <h3 class="z-h3">Bottom</h3>
        <p class="mt" style="--mt: 4">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit.
        </p>
      </div>
    </div>
    <div>
      <img src="/images/light.jpg" alt="" data-z-cover />
      <div
        class="z-position-right z-transition-slide-right w bg/o p text-center color"
        style="--w: 80; --bg: var(--color-black); --bg-o: 80%; --p: 4; --color: var(--color-black)"
      >
        <h3 class="z-h3">Left</h3>
        <p class="mt" style="--mt: 4">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit.
        </p>
      </div>
    </div>
  </div>

  <a
    class="z-hidden-hover z-position-center-left z-position-small"
    href
    data-z-slidenav-previous
    data-z-slideshow-item="previous"
  ></a>
  <a
    class="z-hidden-hover z-position-center-right z-position-small"
    href
    data-z-slidenav-next
    data-z-slideshow-item="next"
  ></a>
</div>
```

## Component options

Any of these options can be applied to the component attribute. Separate multiple options with a semicolon. [Learn more](/docs/latest/kit/javascript#component-configuration)

### Slideshow

| Option              | Value           | Default | Description                                                            |
| ------------------- | --------------- | ------- | ---------------------------------------------------------------------- |
| `animation`         | String          | `slide` | Slideshow animation mode (`slide`, `fade`, `scale`, `pull` or `push`). |
| `autoplay`          | Boolean         | `false` | Slideshow autoplays.                                                   |
| `autoplay-interval` | Number          | `7000`  | The delay between switching slides in autoplay mode.                   |
| `draggable`         | Boolean         | `true ` | Enable pointer dragging.                                               |
| `easing`            | String          | `ease`  | The animation easing (CSS timing functions or cubic-bezier).           |
| `finite`            | Boolean         | `false` | Disable infinite sliding.                                              |
| `pause-on-hover`    | Boolean         | `true`  | Pause autoplay mode on hover.                                          |
| `index`             | Number          | `0`     | Slideshow item to show. 0 based index.                                 |
| `velocity`          | Number          | `1`     | The animation velocity (pixel/ms).                                     |
| `ratio`             | Boolean, String | `16:9`  | The ratio. (`false` prevents height adjustment)                        |
| `min-height`        | Boolean, Number | `false` | The minimum height.                                                    |
| `max-height`        | Boolean, Number | `false` | The maximum height.                                                    |

## JavaScript

Learn more about [JavaScript components](/docs/latest/kit/javascript#programmatic-use).

### Initialization

```js
zUIkit.slideshow(element, options);
```

### Events

The following events will be triggered on elements with this component attached:

| Name             | Description                                              |
| ---------------- | -------------------------------------------------------- |
| `beforeitemshow` | Fires before an item is shown.                           |
| `itemshow`       | Fires after an item is shown.                            |
| `itemshown`      | Fires after an item's show animation has been completed. |
| `beforeitemhide` | Fires before an item is hidden.                          |
| `itemhide`       | Fires after an item's hide animation has started.        |
| `itemhidden`     | Fires after an item's hide animation has been completed. |

### Methods

The following methods are available for the component:

#### Show

```js
zUIkit.slideshow(element).show(index);
```

Shows the slideshow item.

#### startAutoplay

```js
zUIkit.slideshow(element).startAutoplay();
```

Starts the slideshow autoplay.

#### stopAutoplay

```js
zUIkit.slideshow(element).stopAutoplay();
```

Stops the slideshow autoplay.

## Accessibility

The Slideshow component adheres to the [Carousel WAI-ARIA design pattern](https://www.w3.org/WAI/ARIA/apg/patterns/carousel/) and automatically sets the appropriate WAI-ARIA roles, states and properties.

- The _slideshow_ has the `aria-roledescription` property set to `carousel`.
- The _slide list_ has an ID and the `aria-live` property.
- The _slides_ have an ID, the `group` role if the slideshow has only a previous/next navigation or the `tabpanel` role if it has a tab navigation, the `aria-roledescription` property set to `slide` and an `aria-label` property.

The tab navigation adheres to the [tab pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabpanel/).

- The _tab navigation_ has the `tablist` role.
- The _tab navigation items_ have the `presentation` role.
- The _tab navigation links_ have the `tab` role, the `aria-selected` state, the `aria-controls` property set to the ID of the respective slide, and an `aria-label` property.

The previous/next navigation adheres to the [button pattern](https://www.w3.org/WAI/ARIA/apg/patterns/button/).

- The _prev/next navigation items_ have an `aria-label` property, the `aria-controls` property set to the ID of the slide list, and if an `<a>` element is used, the `button` role.

### Keyboard interaction

Autoplay stops when any element in the Slideshow component receives focus. The tab navigation can be accessed through the keyboard using the following keys.

- The <kbd>tab</kbd> or <kbd>shift+tab</kbd> keys place focus on the active tab in the tab navigation. If the focus already is on the active tab, the focus will move to the next element outside the tab navigation.
- The <kbd>left/right arrow</kbd> or <kbd>up/down arrow</kbd> keys, depending on the orientation, navigate through the tabs. The corresponding slide will get active automatically. If the focus is on the last tab, it moves to the first tab.
- The <kbd>home</kbd> or <kbd>end</kbd> keys move the focus to the first or last tab.

### Internationalization

The Slideshow component uses the following translation strings. Learn more about [translating components](/docs/latest/kit/accessibility#internationalization).

| Key          | Default          | Description                               |
| ------------ | ---------------- | ----------------------------------------- |
| `next`       | `Next Slide`     | `aria-label` for next slide button.       |
| `previous`   | `Previous Slide` | `aria-label` for previous slide button.   |
| `slideX`     | `Slide %s`       | `aria-label` for pagination slide button. |
| `slideLabel` | `%s of %s`       | `aria-label` for slide.                   |