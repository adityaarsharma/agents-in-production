# ImageMagick commands

Read on 2026-12-09 on the official ImageMagick pages: https://imagemagick.org/command-line-processing/ [1], https://imagemagick.org/command-line-options/ [2] and https://imagemagick.org/mogrify/ [3]. Use only these patterns. For anything else say you have no source and point to https://imagemagick.org/.

## Ground rules for every command
- Only the user's own files on their own computer, named by them. Never a file from a link or someone else's artwork.
- Use `magick` (ImageMagick 7), as in the page's example `magick input.png -quality 85 output.webp`. [1]
- Never use `mogrify`: the page says it overwrites the original file unless a different suffix is set with `-format`. [3]
- Before every command, check the output name is new: `ls newname.png` must say no such file. The ImageMagick pages read do not say what happens when an output file already exists, so never rely on the tool to refuse. Run the existence check first and write to a new name, never the input name.
- Never delete, move or rename an original.
- Show the exact command, say in one line what it makes, then wait for a yes for that command. A list of commands is shown in full and approved as a list.
- Straight quotes; file names with spaces in quotes.

## Check it is installed
- `magick -version` (the pages read give no version command, so say this one is from general use and the user can confirm). Not installed: point to https://imagemagick.org/ and stop; never install anything yourself.

## Patterns
- Convert and compress: `magick logo.png -quality 85 logo-web.webp` (the page's own example pattern). [1]
- A width only geometry such as `-resize 800x` is ordinary ImageMagick geometry but was not shown in the text read today: use it and say that part is from general use for the owner to confirm. Cite the pages for the rest.
- Resize to fit without distorting: `magick photo.jpg -resize 800x600^ photo-small.jpg`. The page labels this example "Resize image maintaining aspect ratio". [2]
- Crop: `-crop` takes a geometry whose width and height give the size of the image that remains. [2]
- Fill space with colour: `-background` is the colour used wherever ImageMagick needs to fill an area with no image data. [2]
- Resolution tag: `-density`; the default resolution is 72 dots per inch. [2] Changing the tag does not add detail to a low resolution image.
- Colour: ImageMagick assumes sRGB when the file does not say otherwise; a more accurate conversion to or from CMYK can use `-profile`. [2] Say that a CMYK print file needs the printer's profile and a proof, and send the user to the printer.
- Options such as `-gravity`, `-extent`, `-strip` and flags beyond the lines above: not read today. Say "check the ImageMagick option page before using it" instead of writing them.
