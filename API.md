This is the first proposition of **ribs**'s `api`.
Please drop any feedback into this [issue](https://github.com/ngryman/ribs/issues/2).

## Image manipulation

This is the most low level component of **ribs**. It provides a simple way to apply a set of successive operations to images, the whole being asynchronous.

The main idea here is to mimic what developers already know, being super easy to use and providing a good level of customization.
Keeping this in mind, it is inspired by some **jQuery**-like principles:
 - **fluent** in order to chain operations easily.
 - based on a **queue** (a pipeline) that will execute all operations sequentially.
 - as **modular** as possible: each operation will be a separate module allowing to add new ones easily.
 - provide **hooks** in order to customize existing operations behaviors.

For now, only two operations are planned:
 - **shrink**: resizes the image down preserving aspect ratio.
 - **crop**: crops the image to the given area.

When a size or an offset is required to execute an operation, it can be `number`, a `string` or a *formula*. I'll explain this [later](#formulas).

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

### `shrink`

## Any feedback?

Drop it in [here](https://github.com/ngryman/ribs/issues/2).
Thanks!