# Optimizations

## Images
- Compression
- Lazy loading
- Progressive enhancement
- Client HTTP hints
- Responsive images
- Adaptive images
- Blur effect
- Solid primary color

## Videos
- Progressive enhancement
- Replace GIFs with videos
- Responsive poster image
- Streaming
- Videos with no audio
- Preload

## Fonts
- Font display decorator
- FOUT/FOIT with class
- Data URI
- Preload
- Progressive enhancement
- Async CSS loading
- Font face observer

## CSS
- Lazy loading
- Critical CSS rendering

## JavaScript
- Lazy loading
- Web workers
- Defer vs async

---

## One CSS pixel is not equal to one pixel of your browser

```js
var scale = window.devicePixelRatio;
```

---

## Responsive images

```html
<picture>
  <source
    srcset="baby-s.jpg 300w,
            baby-s.jpg 600w,
            baby-s.jpg 1200w,
            baby-s.jpg 2000w"
    sizes="(min-width: 2420px) 2000px,
           (min-width: 720px) 33.3vw,
           (min-width: 500px) calc(100vw - 2rem),
           100vw"
    src="baby.jpg"
    alt="My cute baby"
  >

  <img
    srcset="baby-s.jpg 300w,
            baby-s.jpg 600w,
            baby-s.jpg 1200w,
            baby-s.jpg 2000w"
    sizes="(min-width: 2420px) 2000px,
           (min-width: 720px) 33.3vw,
           (min-width: 500px) calc(100vw - 2rem),
           100vw"
    src="baby.jpg"
    alt="My cute baby"
  >
</picture>
```

---

## Adaptive media loading

```js
if ("connection" in navigator) {
  if (navigator.connection.saveData === true) {
    // Implement data-saving operations here
  }
}

const memory = navigator.deviceMemory;
console.log(`This device has at least ${memory} GB of RAM.`);
```

```js
let workerList = [];
for (let i = 0; i < window.navigator.hardwareConcurrency; i++) {
  let newWorker = {
    worker: new Worker("cpuworker.js"),
    inUse: false
  };
  workerList.push(newWorker);
}
```

---

## Small images with blur effect

```html
<img src="img_test.jpg" alt="" loading="lazy" class="blur">
```

```css
.blur {
  background-image: url("img_test_blured.jpg"); /* A 1KB blurred image */
  background-repeat: no-repeat;
  background-size: cover;
  animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}
```

---

## Solid primary color as background

Use a solid background color for each element until the image is fully received.

---

## CSS sprites

Instead of making a separate network request for each icon, combine them into a single image and crop the needed part.

---

## Script loading modes

```html
<script></script>
<script async></script>
<script defer></script>
<script type="module"></script>
<script type="module" async></script>
```
