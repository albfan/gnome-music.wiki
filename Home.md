# wiki for gnome-music developers

- [Find something to work on](#find-something-to-work-on)
- [indexing new files](#indexing-new-files)
- [Using jhbuild](#using-jhbuild)
- [Debugging gnome-music](#debugging-gnome-music)
- [Indexing your music: tracker](#indexing-your-music-tracker)
- [tracker info: queries](#tracker-info-queries)
- [Info for prefixes in sparql](#info-for-prefixes-in-sparql)
- [Editing mp3 tag info](#editing-mp3-tag-info)
- [Nasty reindexing of tracker files](#nasty-reindexing-of-tracker-files)

## Find something to work on

Check https://wiki.gnome.org/Apps/Music/Roadmap for official issues to work on

## indexing new files

gnome-music read your songs on ~/Music dir. If you add new files and don't see in gnome-music index it instantly with:

    $ tracker index --file ~/Music

## Using jhbuild

inside jhbuild you don't have same resources as in your host system. e. g. gst-plugins-ugly is not part of resources installed, and it is needed to play mp3 files. A trick to play them is to symlink needed plugins:

    $ ln -s /usr/lib/gstreamer-1.0/libgstmpg123.so /home/alberto/jhbuild/install/lib/gstreamer-1.0/

A standard solution will be to install gst-plugins-ugly by hand. Nowadays gst version is 1.10.2 but could vary in time

    $ jhbuild shell
    $ wget https://gstreamer.freedesktop.org/src/gst-plugins-ugly/gst-plugins-ugly-1.10.2.tar.xz
    $ tar xvfz gst-plugins-ugly-1.10.2.tar.xz
    $ cd gst-plugins-ugly-1.10.2
    $ ./autogen.sh --prefix $JHBUILD_PREFIX
    $ make
    $ make install

## Debugging gnome-music

It is always worth to debug with some visual helpers. Using [pudb](https://github.com/inducer/pudb) you can ease the process

See you need to execute till line 62 (from gi.repository import GIRepository) because other way you cannot import modules from widgets (they will have missing imports)

    from gi.repository import Gd, Gdk, GdkPixbuf, GLib, GObject, Gtk, Pango                                                   
    File "/home/alberto/jhbuild/install/lib/python3.5/site-packages/gi/importer.py", line 127, in find_module
    'introspection typelib not found' % namespace)

## Indexing your music: tracker

Track is an indexer. It collects metadata for files. Gnome music uses it to search music (only under your Music user dir). Music files needs to have metadata [id3 tags]https://en.wikipedia.org/wiki/ID3)

- Check your indexed files:

        tracker status

- Index Music folder:

        tracker index --file ~/Music

- Look for your indexed albums:

        tracker search --music-albums

## tracker info: queries

After your filesystem is indexed by tracker, gnome-music extracts music from XDG_MUSIC_DIR using sparql. Here is an intro to understand sparql

https://www.youtube.com/watch?v=FvGndkpa4K0

To check your results:

    $ tracker sparql -q <query>

Where a basic query is: [gnomemusic/query.py:209](https://github.com/albfan/gnome-music/blob/master/gnomemusic/query.py#L209)

## Info for prefixes in sparql

https://developer.gnome.org/ontology/unstable/index.html there you can check what `nmm` (nemopuk multimedia), `nie` (Nepomuk Information Element) stands for

## Editing mp3 tag info

There's plenty of mp3 tag editor, one of them is kid3 http://kid3.sourceforge.net

## Nasty reindexing of tracker files

Stop tracker 

    $ tracker daemon -k

Clean all tracker db and cache

    $ rm -rf ~/.cache/tracker
    $ rm -rf ~/.config/tracker
    $ rm -rf ~/.local/share/tracker

Start tracker again

    $ tracker daemon -s

Watch tracker status

    $ tracker daemon

To check how tracker detects changes use watch option and edit file (with kid3 for example)

    $ tracker daemon -w

If you see output few seconds before save changes all is working as expected.