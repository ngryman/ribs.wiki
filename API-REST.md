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

### Middleware

### Node module

### Native module

## Contact

- Twitter: https://twitter.com/getribs
- Mailing list: http://groups.google.com/group/getribs
- Issues: https://github.com/ngryman/ribs/issues