### All pattern pack configuration is done via the `cgpack.json` file inside a pattern pack's folder.

The `cgpack.json` file has the following fields:
- `DisplayName` - The display name of the pack
- `ThumbnailPath` - The path to the thumbnail relative to the root of the pack. 
  - For instance, if the thumbnail is in `Cybergrind/Patterns/{Pack}/thumb.png` this field will be `thumb.png`
- `EnabledPatterns` - An array that contains the filenames of all the enabled patterns in the pack.
