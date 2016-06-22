# API

[ribs.src](#ribs.src) |
[ribs.dest](#ribs.dest) |
[ribs.protocol](#ribs.protocol)

## ribs.src(globs[, options])

```js
ribs.src('*.png')
ribs.src('file://~/*.png')
ribs.src('http://example.org/*.png')
ribs.src('s3://example/*.png')
```

## ribs.dest(uri[, options])

```js
ribs.dest('~')
ribs.dest('file://~')
ribs.dest('http://example.org')
ribs.dest('s3://example')
```

## ribs.protocol(protocol, src, dest)

```js
import s3 from 'vinyl-s3'

ribs.protocol('http', s3.src, s3.dest)
```