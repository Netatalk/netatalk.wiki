For bootstrap:
```
apk add libtool autoconf automake pkgconfig
```

For compilation:
```
apk add avahi-dev build-base gcc cups cups-dev libgcrypt-dev
```

Berkeley DB:
As of [Alpine 3.13.0](https://wiki.alpinelinux.org/wiki/Release_Notes_for_Alpine_3.13.0), BDB is a deprecated package, so building BDB from code is required on Alpine. These are the rough steps:

1. Get the latest v5 tarball of BDB, e.g.: [v5.3.28](https://github.com/berkeleydb/libdb/releases/tag/v5.3.28)
2. Extract the tarball
3. From the source root, cd to the `build_unix` dir
4. Run the `../dist/configure` script
5. Run `make` then `make install`
6. Configure netatalk with e.g.: `./configure --with-bdb=/usr/local/BerkeleyDB.5.3`