This is the first proposition of **ribs**'s `api`.
Please drop any feedback into this [issue](https://github.com/ngryman/ribs/issues/2).

## Image manipulation

This is the most low level component of **ribs**. It provides a simple way to apply a set of successive operations to images, the whole being asynchronous.

The main idea here is to mimic what developers already know, being super easy to use and providing a good level of customization.
After some reflection, the `api` mimics some **jQuery**'s style principle:
 - **fluent** in order to chain operations easily.
 - based on a **queue** (a pipeline) that will execute all operations sequentially.
 - be as modular as possible: each operation will be a separate module allowing to add new ones easily.
 - provide **hooks** in order to customize existing operations behaviors.

For now, only two base operations are planned:
 - **shrink**: resizes the image down and preserving aspect ratio.
 - **crop**: crops the image to the given area.

When a size or offset is required to execute an operation, it can be `number`, a `string` or a *formula*.

## Any feedback?

Drop it in [here](https://github.com/ngryman/ribs/issues/2).
Thanks!