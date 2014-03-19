This is the first proposition of **ribs**'s `api`.
Please drop any feedback into this [issue](https://github.com/ngryman/ribs/issues/2).

This is the most low level component of **ribs**. It provides a simple way to apply a set of successive async operations to images.

The main idea here is to mimic what developers already know, being super easy to use and providing a good level of customization.
Keeping this in mind, it is inspired by some **jQuery**-like principles:
 - **fluent** in order to chain operations easily.
 - based on a **queue** (a pipeline) that will execute all operations sequentially.
 - as **modular** as possible: each operation will be a separate module allowing to add new ones easily.
 - provide **hooks** in order to customize existing operations behaviors.
 - be **gentle** and do not crash or throw errors when not needed.

For now, only two operations are planned:
 - **resize**: resizes the image preserving aspect ratio.
 - **crop**: crops the image to the given area.

When a size or an offset is required to execute an operation, it can be `number`, a `string` or a *formula* (see **Formulas** [section](#formulas)).

Right of the bat, here is an example:
```javascript
// shrink by 50%, crop from center 50% of the height and save as `webp`
ribs.open('in.png')
  .resize({ width: 'x50' })
  .crop({ height: 'x50' })
  .save('out.webp')
  .done(callback);

// ... with short style
ribs('in.png')
  .resize({ width: 'x50' })
  .crop({ height: 'x50' })
  .save('out.webp')
  .done(callback);

// ... with a generic style
ribs
  .use('open', 'in.png')
  .use('resize', { width: 'x50' })
  .use('crop', { height: 'x50' })
  .use('save', 'out.webp')
  .done(callback);

// ... with a bulk style
ribs.use([
  { operation: 'open', params: 'in.png'},
  { operation: 'resize', params: { width: 'x50' }},
  { operation: 'crop', params: { height: 'x50' }},
  { operation: 'save', params: 'out.webp'}
], callback);
```

More compact invocation also exist:
```javascript
// compact style
ribs('in.png', 'out.webp', callback)
  .resize({ width: 'x50' })
  .crop({ height: 'x50' });

// ... with a bulk style
ribs('in.png', 'out.webp', [
  { operation: 'resize', params: { width: 'x50' }},
  { operation: 'crop', params: { height: 'x50' }},
], callback);
```

### Formulas

Formulas are used to dynamically compute a **size** or an **offset**.
A formula is a succession of pairs of operators / operands applied to an **initial value**. By default this value is the corresponding original value extracted from the source image.

An operator is one of the following letter:
 - `-`: deducts value.
 - `x`: multiplies by percentage.
 - `a`: adds value.
 - `r`: rounds down to the nearest.

An operand is simply a `number`.

Here are some examples of formulas:
 - `x50`: takes `50%` of the source.
 - `-50`: deduct `50px` from the source.
 - `-10r50`: deduct `10px` from the source and round it down to a multiple of `50px`.

A formula can be prefixed with a **constant value**. If so, this value will be used as the **initial value**.
So for example, `100x50-10` will give `40`, no matter what the original size of an image is. This can be useful to apply a constraint to a fixed value, let's say a screen size for example. 

### Basic operations

#### `resize`

It *shrinks* an image to the given size. It always preserves aspect ratio and do not upscale by default.
This default behavior can be modified with [hooks](#hooks).

##### Arguments

 - `width`: Width of the image after resize. By default this is equal to the source `width` of the image. If `height` is omitted, source aspect ratio is used to deduct `height`.
 - `height`: Height of the image aftèr resize. By default this is equal to the source `height` of the image. If `width` is omitted, source aspect ratio is used to deduct `width`.

##### Examples

```javascript
ribs('in.png', 'out.png').resize({ width: 'x50' });
ribs('in.png', 'out.png').resize({ height: 100 });
ribs('in.png', 'out.png').resize({ width: '100', height: -10 });
```

##### Hooks

`resize` comes with a default **constraints hook**. It ensures aspect ratio is preserved and prevents upscale. The signature is `hook(dstWidth, dstHeight, srcWidth, srcHeight)` and can be registered with `ribs.hook('resize', 'constraints', hook)`.

#### `crop`

It *crops* images to the given area. It also ensures the area is contained in the image.
By default this area is centered around the center of the image (the anchor). You can specify a predefined anchor with the `anchor` parameter, or directly coordinates with `x` and `y` parameters. You can also alter the crop direction with the `gravity` parameter.
This default behavior can be modified with [hooks](#hooks).

##### Arguments

 - `width`: Width of the area to crop. By default this is equal to the source `width` of the image.
 - `height`: Height of the area to crop. By default this is equal to the source `height` of the image.
 - `x`: The horizontal coordinate of the anchor. By default this is the horizontal center of the image.
 - `y`: The vertical coordinate of the anchor. By default this is the vertical center of the image.
 - `anchor`: Predefined anchor. By default this is `center`.
 - `gravity`: Direction of the crop. By default this is `center`.

##### Example

```javascript
ribs('in.png', 'out.png').crop({ width: 'x50', height: 'x30' });
ribs('in.png', 'out.png').crop({ width: 'x50', height: 'x50', anchor: 'tl' });
ribs('in.png', 'out.png').crop({ width: 'x50', height: 'x50', x: 'x33', y: 'x33', gravity: 'tl' });
```

##### Hooks

`crop` comes width a default **constraints hook**. It centers the area around a given point and ensures this area is contained in the image. The signature is `hook(width, height, x, y, srcWidth, srcHeight` and can be registered with `ribs.hook('crop', 'constraints', hook)`.

### Custom operations

Custom operations can be created. An operation is simply a `node` module which only exports a `function` with the following signature: `operation(params, image, next)`. In fact if you already are familiar with [express], operations can be seen as middlewares, but for image processing.

Operations are called sequentially, passing the result to the following one. They can be registered with `ribs.add(name, operation)`.

They are invoked with `this` defined to the current pipeline instance. This allows to access common stuff such as hooks.

##### Arguments

- `params` exposes the parameters of the operation.
- `image` reprensents the image to be manipulated, exposing raw pixels. Once the dirty stuff done, it passes it to the next operation.
- `next(err, image)` is a reference to the next operation in the pipeline.

[express]: https://github.com/visionmedia/express

##### Example

```javascript
// alter opacity of an image
function opacify(params, image, next) {
  // maps over each color components and only alter alpha component
  image.map(function(color, i) {
    if (4 == i % 4) return color * params.ratio;
    return color;
  });
}

// lighten an image
function lighten(params, image, next) {
  // maps over each pixels and lighten them
  image.mapPixel(function(pixel, i) {
    pixel.r += pixel.r * params.ratio;
    pixel.g += pixel.g * params.ratio;
    pixel.b += pixel.b * params.ratio;
    return pixel;
  });
}
```

### Hooks

**Hooks** provides a way to customize some crucial part of an operation, without re-implementing it. For example, each operation applies constraints to given arguments by default. This typically can be customized via a **constraints hook**:
```javascript
// dumb hook that just divide everything by 2
ribs.hook('resize', 'constraints', function(dstWidth, dstHeight, srcWidth, srcHeight) {
  return {
    width: Math.floor(srcWidth / 2);
    height: Math.floor(srcHeight / 2);
  };
});
```

The number of hooks available and their signature vary for each operation. The operation itself should document about hooks it provides, and how to implement them.

## Low level objects

Behind the scene, **ribs** instantiates and returns a `Pipeline` that manipulate an instance of `Image`.

### `Pipeline`

`ribs()` and `ribs#open` both return an instance of `Pipeline`. So every other method you call after that are `Pipeline`'s methods.

`Pipeline` is a core object that handle operations and hooks registration and invocation. It also off emit useful events to plug additional code to the process.

#### `start` event

It is emitted right before the first operation is invoked.

```javascript
var p = ribs(src, dst);
p.on('start', function() {
  console.log('start processing: ' + src);
  p.now = Date.now();
});
```

#### `end` event

It is always emitted right after the last operation is invoked.

```javascript
var p = ribs(src, dst);
p.on('end', function(err, image) {
  if (err)
    return console.error('processing failed: ' + err.message);

  var delta = ((Date.now() - p.now) / 1000).toFixed(2);

  console.log('end processing: ', src, ' → ', dst, ', in ', delta, ' seconds');
  console.log('  - width:  ', image.width);
  console.log('  - height: ', image.height);
  console.log('  - pixels: ', image.length / image.channels);
});
```

#### `success` event

It is emitted right after the last operation is invoked, only if the whole process was a success.

```javascript
var p = ribs(src, dst);
p.on('success', function(image) {
  var delta = ((Date.now() - p.now) / 1000).toFixed(2);

  console.log('end processing: ', src, ' → ', dst, ', in ', delta, ' seconds');
  console.log('  - width:  ', image.width);
  console.log('  - height: ', image.height);
  console.log('  - pixels: ', image.length / image.channels);
});
```

#### `error` event

It is emitted directly after an error occurred.

```javascript
var p = ribs(src, dst);
p.on('error', function(error) {
  console.error('processing failed: ' + err.message);
});
```

#### `operation:before` event

It is emitted right before an operation is invoked.

```javascript
var p = ribs(src, dst);
p.on('operation:before', function(name, params) {
  console.log('run ', name, ': ', params);
});
```

#### `operation:after` event

It is emitted right before an operation is invoked.

```javascript
var p = ribs(src, dst);
p.on('operation:after', function(name, finalParams) {
  // finalParams contains initial params eventually modified by hooks
  console.log('run ', name, ': ', finalParams);
});
```

### `Image`

`Image` is the most important object of **ribs**. It holds image's metadata and pixels data. Every operation manipulates an `Image` and passes it to the next operation in the queue. Only the `open` operation creates a new instance of `Image`, other operation just reference it. In other words, it's always the same instance that is manipulated.

It is a native object, acting as a low level front-end for native operation. Every bundled operation is implemented natively and exposed through an `Image` method.

So basically if you want to process images your way without `ribs` and `Pipeline` flavors, you can:

```javascript
// welcome to the callback hell ;)
// note: promises will be supported when they will be available natively in node
fs.readFile(src, function(err, data) {
  Image.decode(data, function(err, image) {
    image.resize(200, 200, function(err) {
      image.crop(100, 100, 50, 50, function(err) {
        image.encode(dst, 100, function() {
          fs.writeFile(dst, function(err, data) {
            console.log('yay!');
          });
        });
      });
    });
  });
});
```

## Any feedback?

Drop it in [here](https://github.com/ngryman/ribs/issues/2).
Thanks!

[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/17d3c58133e112d7c2bc8bb0628f9a5c "githalytics.com")](http://githalytics.com/ngryman/ribs)