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

Credit: [forum.amiga.org](https://forum.amiga.org/index.php?PHPSESSID=l6c93qk26l30f45obsr5u7l4e0&topic=38107.msg418264#msg418264)