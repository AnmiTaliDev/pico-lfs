# pico-lfs

A modern, responsive stylesheet for Linux From Scratch (LFS) and Beyond Linux From Scratch (BLFS) books based on Pico CSS design principles.

This project is a descendant of https://github.com/AnmiTaliDev/blfs-css rebuilt with a proper modern design.

## Usage

### Direct replacement

Replace the existing `lfs.css` file in your generated LFS or BLFS book HTML directory:

```bash
cp lfs.css /path/to/lfs-html/stylesheets/lfs.css
```

Or for root-level HTML layouts:

```bash
cp lfs.css /path/to/lfs-html/lfs.css
```

### Building LFS with custom CSS

When rendering the LFS book with `render-html.sh` or DocBook XSL stylesheets, point the stylesheet target to `lfs.css`.

## License

This project is distributed under the MIT License. See LICENSE for details.
