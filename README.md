# amz-img

Amazon product image hosting. Public repository: image URLs are used in Amazon flat files / spreadsheets.

## Structure

One folder per SKU at the repository root. Images inside are named by order:

```
<SKU>/1.jpg   main image
<SKU>/2.jpg
<SKU>/3.png
...
<SKU>/10.jpg
```

Rules:
- SKU folder names: letters, numbers, `-` and `_` only. No spaces, no Chinese characters.
- Image names: `1` to `10` plus `.jpg` or `.png`, lowercase extension.
- Single image under 2 MB.

## Image URL for Amazon spreadsheet

CDN link (preferred):

```
https://cdn.jsdelivr.net/gh/kim-png1/amz-img@main/<SKU>/1.jpg
```

Raw link (backup):

```
https://raw.githubusercontent.com/kim-png1/amz-img/main/<SKU>/1.jpg
```

Excel formula to build the main image URL from a SKU in cell A2:

```
="https://cdn.jsdelivr.net/gh/kim-png1/amz-img@main/"&A2&"/1.jpg"
```

Change `1.jpg` to `2.jpg`, `3.jpg` etc. for other images. Match the real file extension.

## Uploading

Web upload: Add file -> Upload files, drag SKU folders in. GitHub limits browser uploads to 25 MiB per file and 100 files at a time; in practice upload one SKU (up to 10 images) per batch.

For larger batches use GitHub Desktop: clone this repository, copy SKU folders in, commit, push.
