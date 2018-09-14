Welcome to the lrzsz wiki!

    ~$ mkdir lrzsz;cd lrzsz
    ~$ apt-get source lrzsz
    ~$ sudo apt-get build-dep lrzsz
    ~$ cd lrzsz-0.12.21/
    ~$ export PATH=/opt/lemonix/cdt/bin:$PATH
    ~$ cp -f /usr/share/misc/config.guess /usr/share/misc/config.sub .
    ~$ touch stamp-h.in
    ~$ touch -d yesterday aclocal.m4
    ~$ rm -rf debian/tmp
    ~$ rm -f build-stamp config.guess config.sub po/lrzsz.pot 'po/*.gmo' debian/files debian/rejected debian/substvars
    ~$ cp -f /usr/share/misc/config.guess /usr/share/misc/config.sub .
    ~$ CC=arm-linux-gcc CXX=arm-linux-g++ ./configure --host=arm-linux --target=arm --prefix=/usr --mandir=/usr/share/man --program-transform-name=s/l//
    ~$ touch stamp-h.in
    ~$ touch -d yesterday aclocal.m4
    ~$ make
    ~$ arm-linux-strip src/lrz
    ~$ arm-linux-strip src/lsz
