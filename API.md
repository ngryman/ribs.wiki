This is the first proposition of **ribs**'s `api`.
Please drop any feedback into this [issue](https://github.com/ngryman/ribs/issues/2).

## Image manipulation

This is the most low level component of **ribs**. It provides a simple way to apply a set of successive async operations to images.

The main idea here is to mimic what developers already know, being super easy to use and providing a good level of customization.
Keeping this in mind, it is inspired by some **jQuery**-like principles:
 - **fluent** in order to chain operations easily.
 - based on a **queue** (a pipeline) that will execute all operations sequentially.
 - as **modular** as possible: each operation will be a separate module allowing to add new ones easily.
 - provide **hooks** in order to customize existing operations behaviors.

For now, only two operations are planned:
 - **shrink**: resizes the image down preserving aspect ratio.
 - **crop**: crops the image to the given area.

When a size or an offset is required to execute an operation, it can be `number`, a `string` or a *formula*. I explain this more details in the **Formulas** [section](###formulas).

Right of the bat, here is a example:
```javascript
// shrink by 50% and crop from center 50% of the height
ribs.open('in.png')
  .shrink({ width: 'x50' })
  .crop({ height: 'x50' })
  .save('out.png');

// ... with short style
ribs('in.png', 'out.png')
  .shrink({ width: 'x50' })
  .crop({ height: 'x50' });

// ... with a generic style
ribs('in.png', 'out.png')
  .apply('shrink', { width: 'x50' })
  .apply('crop', { height: 'x50' });

// ... with a batch style
ribs('in.png', 'out.png').apply([
  { operation: 'shrink', params: { width: 'x50' }},
  { operation: 'crop', params: { height: 'x50' }}
]);
```

### Formulas

Formulas are used to compute dynamically a size or an offset. This can be useful to compute sizes relative to the original one or apply constraints.
A formula is a succession of pairs of operators/operands applied to an **initial value**. By default this is the original size or offset of the image.

An operator is one of the following letter:
 - `-`: deducts value.
 - `x`: multiply by percentage.
 - `a`: adds value.
 - `r`: rounds down to the nearest.

An operand is simply a `number`.

Here are some examples of formulas:
 - `x50`: takes `50%` of the source.
 - `-50`: deduct `50` from the source.
 - `-10r50`: deduct `10` from the source and round it down to a multiple of `50`.

A formula can be prefixed with a **constant value**. If so, this value will be used as the **initial value**.
So for example, `100x50-10` will give `40`, no matter what the original size of an image is. This can be useful to apply constraint to a fixed value, let's say a screen size for example. 

### Basic operations

#### `shrink`

It *shrinks* images to the given size. Following [Sencha.io Src] principles, it always preserves aspect ratio and do not upscale by default.

It takes the following named arguments:
 - `width`: Width of the image after shrink. By default this is equal to the source `width` of the image. If `height` is omitted, source aspect ratio is used to deduct `height`. It is mandatory if not `height` was specified.
 - `height`: Height of the image after shrink. By default this is equal to the source `height` of the image. If `width` is omitted, source aspect ratio is used to deduct `width`. It is mandatory if not `width` was specified.

[Sencha.io Src]: http://www.sencha.com/learn/how-to-use-src-sencha-io

#### `crop`

It *crops* images to the given area. Unlike other approaches, this area is always centered around a given point, which is the center of the image by default.

It takes the following names arguments:
 - `width`: Width of the area to crop. By default this is equal to the source `width` of the image.
 - `height`: Height of the area to crop. By default this is equal to the source `height` of the image.
 - `x`: The horizontal coordinate of the center. By default this is the horizontal center of the image.
 - `y`: The vertical coordinate of the center. By default this is the vertical center of the image.

## Any feedback?

Drop it in [here](https://github.com/ngryman/ribs/issues/2).
Thanks!