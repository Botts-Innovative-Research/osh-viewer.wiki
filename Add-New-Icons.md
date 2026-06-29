Use inkscape to convert white .svg icons into .png, with the proper sizing.

Ex: `airplane.svg` -> `airplane.png`
1. Add `fill="#FFFFFF"` to the .svg
2. Use inkscape to convert to .png

```
inkscape airplane.svg \\
--export-type=png \\
--export-filename=airplane.png \\
--export-width=256 \\
--export-height=256
```