# Virtual Icon — Custom Volume Icons Over AFP

## Overview

When a classic Macintosh connects to an AFP file share, the Finder looks for
a specially named file at the root of each volume called `Icon\r` (the four
letters "Icon" followed by a carriage return character, 0x0D). If this file
exists and the volume root directory has the `hasCustomIcon` bit set in its
Finder info, the Finder uses the icon resources inside the file to display a
custom volume icon instead of the generic shared folder.

Netatalk synthesizes a virtual `Icon\r` file entirely in memory.
No file is written to the host filesystem. The server intercepts the relevant
AFP operations and serves the icon data on the fly.

This feature is disabled by default and can be enabled on a per-volume basis
with the `legacy icon` option in `afp.conf`.

## How It Works

### Resource Fork Binary Format

```text
Offset 0:     256-byte resource header
                [4] data_offset    = 256
                [4] map_offset     = 256 + data_len
                [4] data_len       = 1804
                [4] map_len        = 78
                [240] reserved (zero)

Offset 256:   Resource data section
                [4] ICN# length (256)
                [256] ICN# data (32x32 1-bit icon + 32x32 mask)
                [4] icl4 length (512)
                [512] icl4 data (32x32 4-bit color)
                [4] icl8 length (1024)
                [1024] icl8 data (32x32 8-bit color)

Offset 2060:  Resource map
                [16] copy of header fields
                [4]  next_map_handle (0)
                [2]  file_ref (0)
                [2]  attributes (0)
                [2]  type_list_offset (28, from map start)
                [2]  name_list_offset (90, from map start)
                Type list:
                  [2]  num_types - 1 (2, meaning 3 types)
                  3x [4 type + 2 count-1 + 2 ref_offset] = 24 bytes
                Reference list:
                  3x [2 id + 2 name_off + 1 attrs + 3 data_off + 4 handle] = 36 bytes
```

### AFP Operation Interception

| AFP Command | Behavior |
| --- | --- |
| **FPEnumerate** | After normal directory enumeration at volume root, one extra entry is appended for `Icon\r`. Offspring count is incremented by 1. |
| **FPGetFileDirParms** | When `cname()` returns ENOENT for `Icon\r` at volume root, synthesized file parameters are returned (invisible file, empty data fork, resource fork with known length). |
| **FPOpenFork** | When `cname()` returns ENOENT for `Icon\r` at volume root, a virtual `ofork` is allocated with the `AFPFORK_VIRTUAL` flag. The fork points to the pre-built resource fork buffer. Write access is rejected with `AFPERR_OLOCK`. |
| **FPRead** | For virtual forks, data is served directly from the in-memory buffer via `dsi_readinit()`. Data fork reads return EOF immediately. |
| **FPCloseFork** | Virtual forks skip all `ad_close`/flush logic and simply deallocate the ofork. |
| **FPWrite / FPSetForkParms** | Rejected with `AFPERR_OLOCK`. |
| **FPDelete / FPRename / FPMoveAndRename / FPSetFilDirParms** | Rejected with `AFPERR_OLOCK` when targeting `Icon\r` at volume root. |
| **FPGetSrvrInfo** | Unchanged. The ICN# icon continues to be embedded in the server status block by `status.c`. |

### Volume Root Directory

`getdirparams()` in `directory.c` sets the `FINDERINFO_HASCUSTOMICON`
(0x0400) bit in the Finder info flags for `DIRDID_ROOT` when the feature is
enabled. This tells the Finder to look for the `Icon\r` file.

### Virtual CNID

The virtual file uses CNID 16, which is below `CNID_START` (17) and above the
special directory IDs (`DIRDID_ROOT_PARENT` = 1, `DIRDID_ROOT` = 2). CNIDs
3-16 are unassigned and never used by the CNID database, making 16 safe
from collisions.

### File Attributes

The virtual `Icon\r` file reports:

- **Finder flags**: `ATTRBIT_INVISIBLE` (hidden from normal directory listings)
- **Data fork length**: 0 (empty)
- **Resource fork length**: ~2150 bytes (the pre-built resource fork)
- **Unix permissions**: 0444 (read-only regular file)
- **Parent DID**: `DIRDID_ROOT` (2)

### Icon Resource Formats

Each icon is 32x32 pixels. The three resource types store different color
depths:

| Resource | Bits/pixel | Size (bytes) | Format |
| --- | --- | --- | --- |
| `ICN#` | 1 | 256 | 128 bytes icon bitmap + 128 bytes mask, both 32x32 packed 1-bit, MSB first, 4 bytes per row |
| `icl4` | 4 | 512 | 32x32 pixels, 4 bits each (2 pixels per byte, high nibble first), indexed into the standard Mac 4-bit CLUT |
| `icl8` | 8 | 1024 | 32x32 pixels, 8 bits each (1 pixel per byte), indexed into the standard Mac 8-bit CLUT |

All formats are raw pixel data with no header — the dimensions are implied by
the resource type.

### Standard Macintosh Color Lookup Tables

The 4-bit and 8-bit icons use indexed color with fixed system CLUTs:

**4-bit CLUT (16 colors):**

| Index | Color |
|---|---|
| 0x00 | White |
| 0x01 | Yellow |
| 0x02 | Orange |
| 0x03 | Red |
| 0x04 | Magenta |
| 0x05 | Purple |
| 0x06 | Blue |
| 0x07 | Cyan |
| 0x08 | Green |
| 0x09 | Dark Green |
| 0x0A | Brown |
| 0x0B | Tan |
| 0x0C | Light Gray |
| 0x0D | Medium Gray |
| 0x0E | Dark Gray |
| 0x0F | Black |

**8-bit CLUT (256 colors):** The standard Macintosh 8-bit system palette. A
full table can be found in Inside Macintosh: Imaging With QuickDraw, Plate 2.
Key entries include: 0x00 = White, 0xFF = Black, 0xD4 = medium blue. The
palette is arranged in a 6x6x6 color cube (indices 0-214) plus a grayscale
ramp and system colors.

### Converting From Modern Formats

To convert a 32x32 PNG to the Mac icon formats:

1. **ICN#**: Threshold the image to 1-bit (black/white), pack into 128 bytes.
   Generate the mask similarly (typically the icon silhouette). Concatenate
   icon + mask = 256 bytes.

2. **icl4**: For each pixel, find the nearest color in the 4-bit CLUT. Pack
   two pixels per byte (high nibble = left pixel). Total: 512 bytes.

3. **icl8**: For each pixel, find the nearest color in the 8-bit CLUT. One
   pixel per byte. Total: 1024 bytes.
