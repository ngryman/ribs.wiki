## Node

[TL;DR](#tldr)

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