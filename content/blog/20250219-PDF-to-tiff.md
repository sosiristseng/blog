---
title: Convert PDF to TIFF
date: 2025-02-19
tags:
  - document-processing
  - linux
  - research
  - windows
created: 2026-12-26, 15:16:31
modified: 2026-12-26, 21:01:10
---

# Convert PDF to TIFF

## pdftoppm

To install `pdftoppm` (included in `poppler-utils`)

**Ubuntu**

```sh
sudo apt install poppler-utils
```

**conda**

Available in both Windows and Linux.

```sh
conda install -c conda-forge poppler
```

**Usage**

See [documentation](https://www.mankier.com/1/pdftoppm) of `pdftoppm`.

For example, to convert the pdf file to a 300-DPI TIFF image with LZW compression.

```sh
pdftoppm -tiff -tiffcompression lzw -r 300 in.pdf out.tif
```

## ImageMagick

### Install

**Ubuntu**

```sh
sudo apt install imagemagick
```

**Windows**

```powershell
choco install -y imagemagick
```

### Usage

How to convert a `pdf` file to a `tiff` file:

```sh
magick "image.pdf" -density 300 \
        -compress lzw \
        -background white \
        -alpha remove \
        -trim \
        "image_%d.tiff"
```
