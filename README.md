# TGA Reader

A small C library that loads **TGA** image files (including RLE-compressed ones) and converts them to an **ARGB32** pixel buffer, ready to use as a texture. Written at 42 School and used for the textures and sprites of [doom](https://github.com/jsauron/doom).

## API

```c
t_tga *load_tga(const char *path);
void  *free_tga(t_tga *tga);
```

See `tga.man` for the full manual (`man ./tga.man`).

## Build

```sh
git clone https://github.com/jsauron/TGA_reader.git
cd TGA_reader
make
```

## Authors

- [Jeanne Sauron](https://github.com/jsauron)
- [Kawatwist](https://github.com/Kawatwist)
