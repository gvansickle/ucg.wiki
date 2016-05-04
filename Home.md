# Welcome to the UniversalCodeGrep (ucg) wiki!

## Experimental OS X Support

As of [this 2016-05-03 commit](https://github.com/gvansickle/ucg/commit/b9fc8dc569ccf1089dbb83fadfb04d0b69e06e82), `ucg` builds under Apple's OS X Mavericks (version 10.9).  It depends only on the `argp-standalone` and `pcre` packages from Homebrew.  Currently, no OS X `ucg` binaries or tarballs are available, but building from a git clone is easy.  From the root of your git clone:

``````````````sh
$ brew update
$ brew install pcre argp-standalone
$ autoreconf -i
$ mkdir build
$ cd build
$ ../configure
$ make
$ make check
(and if all the tests pass...)
$ make install
``````````````

No tests in the test suite should unexpectedly fail, though the performance tests will be skipped and there is one expected failure.  While there are no known OS X-specific issues, please note that none of the core developers (well, me) has direct access to an OS X machine; if you find any issues, please file as detailed an issue report as you can.

## Experimental PC-BSD Support
