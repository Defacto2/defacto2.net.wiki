### How to: Convert Amiga-era IFF images to PNG on Linux

Install [netpbm](https://netpbm.sourceforge.net/).

```sh
# on Debian based distros
sudo apt-get install netpbm
```

Conversion, [common IFF file extensions include](http://fileformats.archiveteam.org/wiki/ILBM) `.iff`, `.lbm` and `.iff`

```bash
ilbmtoppm < image.ilbm | pnmtopng - > image.png
```
