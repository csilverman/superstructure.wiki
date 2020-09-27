## Breakpoints

Breakpoints currently work as follows:

```
$small: 30em;
$medium: 50em;
$large: 70em;

$breakpoints: (
	small: $small,
	medium: $medium,
	large: $large,
);
```

I have the first set of variables because I haven't switched all my mixins over to the map-based approach yet, but I'll be dropping those at some point.

## Fonts

### `$fonts-path`

```
$fonts-path: '../fonts';
```

This specifies the directory where any local font files are.