This is a composition of all *ribs* legacy wiki pages, **RIP** 💀.

# API cpp

Under the hood, **ribs** implements some of its stuff in `c++`.
The choice was made for 2 main reasons:

 - `node` does not offer image `io` by default, so we need to wrap native libraries for that.
 - Until `asm.js` lands in `node`, performance is way better in native than in JavaScript for algebra.

The native part holds image data and implement core operations. It uses [OpenCV] for image `io` and processing.

[OpenCV]: http://opencv.org

## Classes

### `Image`

The role of the `Image` class is to:

 - Be the front-end of the native part by being the only `c++` binding, and thus minimize bindings surface.
 - Bridge `c++` to JavaScript via `v8`.
 - Add an abstraction layer in order to avoid depending on **OpenCV** code in the JavaScript part.

It holds image's metadata and pixels data by indirectly exposing a `cv::Mat` object. `cv::Mat` is the equivalent of `ribs::Image` in **OpenCV**'s world. Pixels are directly accessible in JavaScript with the `[]` operator.

It also exposes native operations via its methods.

### `Operation`

All operations inherit from the `Operation` abstract class. It offer a basic asynchronous execution facility using `libuv`. It can be seen as a sort of specialized thread for image processing.

In the context of a server, processing images asynchronously is useful because it does not block 1 thread per request and allows more concurrency.

Operations must implement 4 steps:

 - **Prepare** [sync]: fetches image and parameters from JavaScript and prepares the operation.
 - **Process** [async]: the operation implementation. It produces an output that must be stored internally.
 - **Value** [sync]: must return the output value to JavaScript.
 - **Cleanup** [sync]: free memory, cleans stuff not necessary anymore.

`Operation` comes with a `protected` error member. Assign it if an error has occurred. The rest will be handled automatically.

**ribs** provides helper macros to implement an new operation seamlessly.

#### `OPERATION(name, stub)`

It declares a operation class that inherits from `Operation`. It is typically called in the header file of an operation.

##### Arguments

 - `name`: The name of the operation. It should be capitalized.
 - `stub`: A list of private members.

##### Example

This declares a `ResizeOperation` class:

```cpp
OPERATION(Resize,
  Image*   image;
  v8::Persistent<v8::Object> imageHandle;
  uint32_t width;
  uint32_t height;
);
```

#### `OPERATION_PREPARE(name, stub)`

Code to be executed before the operation runs. It is a private method of your class and is typically called in the source file of an operation.

##### Arguments

 - `name`: The name of the operation. It should be capitalized.
 - `stub`: The code.

##### Example

This fetches image and parameters.

```cpp
OPERATION_PREPARE(Resize, {
  // check against mandatory image input (from this)
  image = ObjectWrap::Unwrap<Image>(args.This());

  // create a persistent object during the process to avoid v8 to dispose the JavaScript image object.
  NanAssignPersistent(Object, imageHandle, args.This());

  // store width & height
  width  = args[0]->Uint32Value();
  height = args[1]->Uint32Value();
})
```

#### `OPERATION_PROCESS(name, stub)`

Code to be executed when the operation runs. It is a private method of your class and is typically called in the source file of an operation.

Note that you can't interact with `v8` in this method as it is not thread safe.

##### Arguments

 - `name`: The name of the operation. It should be capitalized.
 - `stub`: The code.

##### Example

This resizes the image asynchronously.

```cpp
OPERATION_PROCESS(Resize, {
  try {
    cv::Mat res;
    cv::resize(image->Matrix(), res, cv::Size(width, height), 0, 0);
    image->Matrix(res);
  }
  catch (const cv::Exception& e) {
    error = "operation error: resize";
  }
})
```

#### `OPERATION_VALUE(name, stub)`

Returns the produced JavaScript value, typically a reference to the image that has been processed. This is necessary because `v8` is not thread safe. So this is here that return you object back to the JavaScript part.

##### Arguments

 - `name`: The name of the operation. It should be capitalized.
 - `stub`: The code.

##### Example

This returns an JavaScript reference to the processed image:

```cpp
OPERATION_VALUE(Resize, {
  image->Sync(imageHandle);
  return NanPersistentToLocal(imageHandle);
})

```
#### `OPERATION_CLEANUP(name, stub)`

Code to be executed when the operation has run. It is a private method of your class and is typically called in the source file of an operation.

##### Arguments

 - `name`: The name of the operation. It should be capitalized.
 - `stub`: The code.

##### Example

This cleans data used by the operation.

```cpp
OPERATION_CLEANUP(Resize, {
  if (!imageHandle.IsEmpty()) NanDisposePersistent(imageHandle);
})
```

---

# API Node module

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

---

# API REST

***This is a draft***

The **API** would be very similar to **Sencha.io Src**:

```
http://[s[shard]].yourdomain.tld
	[/flush]
	[/data]
	[/format[quality]]
	[/orientation]
	[/width[/height]]
	[/art]
	/url
```
Where:

- `shard` *(optional)*. A number between 1 and 4, to distribute loading across subdomains (`s1`, `s2`, `s3`, `s4`).
- `flush` *(optional)*. If `flush` then original image is refetched and its cached copy updated.
- `data` *(optional)*. If `data` then returns a data URL. Also takes a callback suffix and arguments for JSON-P use.
- `format` *(optional)*. This is either jpg or png. Defaults to the original image format.
- `quality` *(optional)*. When the format is jpg, a compression value from 1 to 100. Defaults to 85.
- `orientation` *(optional)*. If 'landscape' or 'portrait', this will swap X/Y constraints if required. Defaults to no effect. 'detect' is experimental to use window.orientation if present.
- `width` *(optional)*. A width in pixels (which overrides the adaptive- or family-sizing). Can also contain formulaic adjustment.
- `height` *(optional)*. A height in pixels, if width is also present. Can also contain formulaic adjustment.
- `art` *(optional)*. A focus point or area in pixels. *To specify*.
- `url` *(required)*. The absolute path of the original image. It must start with http://

**Formulaic adjustments use the following operators:**

- `-`	deduct value
- `x`	multiply by percentage
- `a`	add value
- `r`	round down to the nearest...
- `m`	maximum for mobile browser
- `n`	maximum for non-mobile browser

When using the client library, the following client-side measurements (or their abbreviations) are available at the
start of the width of height parameters:

**Measurement Abbreviation:**

- screen.width:			`sw`
- screen.height:		`sh`
- screen.availWidth:		`saw`
- screen.availHeight:		`sah`
- window.outerWidth:		`wow`
- window.outerHeight:		`woh`
- window.innerWidth:		`wiw`
- window.innerHeight:		`wih`
- document.body.clientWidth:	`bcw`
- document.body.clientHeight:	`bch`
- document.body.offsetHeight:	`boh`
- document.body.offsetWidth:	`bow`

*To specify...*

---

# Build Leptonica

## Mac OS X

### Prerequisites

- download **Command Line Tools**: https://developer.apple.com/downloads
- download **brew**: `ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"`
- donwload image libraries: `brew install libjpeg libpng giflib libtiff webp`
- download **leptonica 1.69**: https://leptonica.googlecode.com/files/leptonica-1.69.tar.gz

### Build

```bash
cd {build_directory}
./configure
make
```

### Troubleshoot

#### Command Line Tools only

`node-gyp` gives the following error: `xcode-select: Error: No Xcode is selected`. **gyp** expects the full Xcode suite to be installed, but it does not really needs to. This is a known bug.

A workaround exists, without having to install the whole stuff:
```bash
# find your node-gyp directory (in the trace of `node-gyp configure`)
cd /usr/local/lib/node_modules/node-gyp/gyp/
# download the proposed patch (sudo)
curl -o issue_292.diff https://codereview.chromium.org/download/issue14887003_1_2.diff
# apply it (sudo)
patch pylib/gyp/xcode_emulation.py issue_292.diff
```

Source: https://github.com/joyent/node/issues/3681

---

# Build libjpeg-turbo

## Windows

### Prerequisites

- download **cmake**: http://www.cmake.org/files/v2.8/cmake-2.8.11.2-win32-x86.exe
- download **nasm**: http://sourceforge.net/projects/nasm/files/latest/download
- `svn co svn://svn.code.sf.net/p/libjpeg-turbo/code/tags/1.3.0 libjpeg-turbo`

### Build

```bash
cd {build_directory}
cmake -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release {source_directory}
nmake
```

Source: https://github.com/aumuell/libjpeg-turbo/blob/master/BUILDING.txt

---

# CLI

*ribs* provides a bundled command line interface for local image manipulation.

## Installation

If you want it to be available globally, please install *ribs* as follow:
```bash
npm install -g ribs --production
```
Note that `--production` makes sure you only fetch mandatory dependencies, not development ones.

## Usage

You now have a `ribs` command available:
```bash
ribs [source] [destination] [options]
ribs [options] -- [source] [destination]
```

### Options

Operations options take a comma separated list of arguments. Those arguments must be specified in a given order. So if you want to omit some of them, just leave them empty (i.e. `100,,5`).

##### `-r`, `--resize[=width[,height]]`

Resizes the `source` image to the given size.<br>
See [resize operation] for more informations.

[resize operation]: https://github.com/ngryman/ribs/wiki/API-Node-module#resize

##### `-c`, `--crop[=width[,height[,x[,y[,gravity=<set>[,anchor=<set>]]]]]]`

Where `<set>={tl,t,tr,r,br,b,bl,l,t,c}`.

Crops the image to the given size.
See [crop operation] for more informations.

[crop operation]: https://github.com/ngryman/ribs/wiki/API-Node-module#crop

##### `-v`, `--verbose`

Verbose mode, logs are more detailed.

##### `-s`, `--silent`

Silent mode, no more logs.

### Pipes

`ribs` support both `stdin` and/or `stdout` pipes.

When piping `stdout`, you can omit the `destination` argument.
When piping `stdin`, you can omit the `source` argument.

Not that when you pipe `stdout`, `ribs` will be `silent`.

#### Examples

Prints the number of bytes of the produced image:
```bash
ribs lena.bmp --resize 100,100 | wc --bytes
```

Downloads a *Gravatar*, resizes it and saves it to `minime.jpg`.
```bash
curl --silent http://www.gravatar.com/avatar/2e1c2b5e153872e9fb021a6e4e376ead.png | ribs minime.jpg --resize 16,16
```

A combination of the 2 previous examples:
```bash
curl --silent http://www.gravatar.com/avatar/2e1c2b5e153872e9fb021a6e4e376ead.png | ribs --resize 16,16 | wc --bytes
```

---

# Image library code

## JPEG

### Read

- http://tpgit.github.io/Leptonica/jpegio_8c_source.html#l00205
- http://sourceforge.net/p/corona/code/HEAD/tree/trunk/corona/src/OpenJPEG.cpp

---

# Install Ubuntu

[TL;DR](#tldr)

## Node

Install a recent version of `node`. For now I have not tested any compatibility with older versions.
For this matter, I personnally like using [nvm] which allow to easy switch between different version of `node`.

To install it: `wget -qO- https://raw.github.com/creationix/nvm/master/install.sh | sh`.<br>
`nvm` depends on `curl`, so you will need it: `sudo apt-get install curl`.<br>
Install a recent version of `node` and use it: `nvm install v0.10`.

## Compilation

You will `make`, `gcc` and all: `sudo apt-get install build-essential`

## Dependencies

For now `ribs` depends on [OpenCV], you can install it using Ubuntu's repositories: `sudo apt-get install libopencv-dev`.

You will also need `grunt` is not already installed: `npm install -g grunt-cli`.

[nvm]: https://github.com/creationix/nvm
[OpenCV]: https://github.com/Itseez/opencv

## TL;DR

```bash
sudo apt-get install curl build-essential libopencv-dev &&
git clone https://github.com/ngryman/ribs.git &&
cd ribs &&
npm install -g grunt-cli && npm install
```

---

# Install Windows

- Python 2.7.6: http://www.python.org/download/releases/2.7.6/#download, `node-gyp` does not support `python >= 3.0.0`.
- Visual Studio 2012 Express: http://go.microsoft.com/?linkid=9816758
- `set PYTHONPATH=C:\Python27 & set PYTHON=%PYTHONPATH%\python.exe`

## References

- https://github.com/LearnBoost/node-canvas/wiki/Installation---Windows
- https://github.com/TooTallNate/node-gyp#installation