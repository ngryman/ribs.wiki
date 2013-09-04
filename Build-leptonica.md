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