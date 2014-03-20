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
ribs source [destination] [options]
```

### Options

##### `-r`, `--resize[=width[,height]]`

Resizes the `source` image to the given size.<br>
See [resize operation] for more informations.

[resize operation]: https://github.com/ngryman/ribs/wiki/API-Node-module#resize

##### `-c`, `--crop[=width[,height[,x[,y[,gravity=<set>[,anchor=<set>]]]]]]`

Where `<set>={tl,t,tr,r,br,b,bl,l,t,c}`.<br>
Crops the image to the given size.<br>
See [crop operation] for more informations.

[crop operation]: https://github.com/ngryman/ribs/wiki/API-Node-module#crop

##### `-v`, `--verbose`

Verbose mode, logs are more detailed.

### Pipes

`ribs` support both `stdin` and/or `stdout` pipes.

When piping `stdout`, you can omit the `destination` argument.
When piping `stdin`, you can omit the `source` argument.

#### Examples

Print the number of bytes of the produced image:
```bash
ribs lena.bmp --resize 100,100 | wc --bytes
```

Downloads a *Gravatar*, resize it and save it to `minime.jpg`.
```bash
curl --silent http://www.gravatar.com/avatar/2e1c2b5e153872e9fb021a6e4e376ead.png | ribs minime.jpg --resize 16,16
```