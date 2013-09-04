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