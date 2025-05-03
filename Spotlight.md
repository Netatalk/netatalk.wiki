## Overview

Starting with version 3.1.0, Netatalk includes a compatibility layer for Apple's
Spotlight technology for searching AFP volumes.

This feature uses a backend that is built on a metadata store, indexing
and search engine provided by [Gnome Tracker](https://tracker.gnome.org/).

The official documentation for using Netatalk with Spotlight support is available in
the online [manual](https://netatalk.io/manual/en/Configuration#spotlight-compatible-search)

![Mac OS X content search](https://netatalk.io/gfx/searching_for_content.png)

Spotlight allows you to search both for file names as well as file contents.

## Changelog

-   STP1: initial release
-   STP2: basic build fixes
-   STP3: full support for complex Spotlight queries and many metadata
    attributes
-   STP4: add support for the older Tracker 0.6 RDF API, eg on Solaris
    and derived platforms
-   3.1.0-alpha1: add support for Tracker from OpenCSW on Solaris
-   3.1.0-beta1: moved documentation to the main manual

## Technical usage notes

### Using Tracker commandline tools on the server

Netatalk must be running, commands must be executed as root and some
environment variables must be set up.

If the .tracker_profile file does not exist, create it first. If you
need to make the environment variables persistent, source
.tracker_profile from /root/.profile. If needed, adjust PREFIX to point
to the base directory Netatalk is installed to, and replace "/var" with
the localstate directory configured at compile time.

    $ su
    # cat .tracker_profile
    PREFIX="/usr/local"
    export XDG_DATA_HOME="$PREFIX/var/netatalk/"
    export XDG_CACHE_HOME="$PREFIX/var/netatalk/"
    export DBUS_SESSION_BUS_ADDRESS="unix:path=$PREFIX/var/netatalk/spotlight.ipc"
    # . .tracker_profile
    #

When using Tracker from OpenCSW you must also update your PATH:

    # export PATH=/opt/csw/bin:$PATH

#### Troubleshooting

If you are seeing an error like this when you try to interact with
tracker:

`Could not connect to Tracker: Failed to load SPARQL backend: Could not open journal for writing, Permission denied`

Please make sure you have the environment variables set up as
described above.

#### Common Tracker commands

Querying Tracker status:

>     # tracker daemon

Stop Tracker:

>     # tracker daemon -t

Start Tracker:

>     # tracker daemon -s

Reindex directory:

>     # tracker index -f PATH

Query Tracker for information about a file or directory:

>     # tracker info PATH

Search Tracker:

>     # tracker search QUERY

#### Advanced Tracker command line configuration

Tracker stores its configuration via Gnome dconf backend which can be
modified with the command **gsettings**.

Gnome dconf settings are per-user settings, so, as Netatalk runs the
Tracker processes as root, the settings are stored in the root user
context and reading or changing these settings must be performed as root
and Netatalk must be running (and again the environment must be set up
as shown above).

    # gsettings list-recursively | grep Tracker
    org.freedesktop.Tracker.Writeback verbosity 'debug'
    ...

The following list describes some important Tracker options and their
default settings.

org.freedesktop.Tracker.Miner.Files index-recursive-directories

> This option controls which directories Tracker will index. Don't change
this option manually as it is automatically set by Netatalk reflecting
the setting of the **spotlight** option of Netatalk volumes.

org.freedesktop.Tracker.Miner.Files enable-monitors true

> The value controls whether Tracker watches all configured paths for
modification. Depending on the filesystem modification backend (FAM on
Linux, FEN on Solaris), this feature may not work as reliable as one
might wish, so it may be safer to disable it and instead rely on
periodic crawling of Tracker itself. See also the option
**crawling-interval**.

org.freedesktop.Tracker.Miner.Files crawling-interval -1

> Interval in days to check the filesystem is up to date in the database,
maximum is 365, default is -1. -2 = crawling is disabled entirely, -1 =
crawling *may* occur on startup (if not cleanly shutdown), 0 =
crawling is forced

### Supported metadata attributes

The following table lists the supported Spotlight metadata attributes

| Description | Spotlight Key |
|-------------|---------------|
| Name | kMDItemDisplayName, kMDItemFSName |
| Document content (full text search) | kMDItemTextContent |
| File type | \_kMDItemGroupId, kMDItemContentTypeTree |
| File modification date | kMDItemFSContentChangeDate, kMDItemContentModificationDate, kMDItemAttributeChangeDate |
| Content Creation date | kMDItemContentCreationDate |
| The author, or authors, of the contents of the file | kMDItemAuthors, kMDItemCreator |
| The name of the country where the item was created | kMDItemCountry |
| Duration | kMDItemDurationSeconds |
| Number of pages | kMDItemNumberOfPages |
| Document title | kMDItemTitle |
| The width, in pixels, of the contents. For example, the image width or the video frame width | kMDItemPixelWidth |
| The height, in pixels, of the contents. For example, the image height or the video frame height | kMDItemPixelHeight |
| The color space model used by the document contents | kMDItemColorSpace |
| The number of bits per sample | kMDItemBitsPerSample |
| Focal length of the lens, in millimeters | kMDItemFocalLength |
| ISO speed | kMDItemISOSpeed |
| Orientation of the document. Possible values are 0 (landscape) and 1 (portrait) | kMDItemOrientation |
| Resolution width, in DPI | kMDItemResolutionWidthDPI |
| Resolution height, in DPI | kMDItemResolutionHeightDPI |
| Exposure time, in seconds | kMDItemExposureTimeSeconds |
| The composer of the music contained in the audio file | kMDItemComposer |
| The musical genre of the song or composition | kMDItemMusicalGenre |

## References

1.  [MDItem](https://developer.apple.com/documentation/coreservices/mditemref/)

2.  [Tracker](https://gnome.pages.gitlab.gnome.org/tracker/docs/developer/)
