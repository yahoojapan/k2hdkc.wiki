# Building [![To Japanese](en.png "Build_jpn")](Build_jpn)
The build method for k2hdkc and k2hdkclinetool is explained below.

1. Install prerequisites before compiling
 - Debian / Ubuntu

 ```
$ sudo aptitude update
$ sudo aptitude install git autoconf autotools-dev gcc g++ make gdb dh-make fakeroot dpkg-dev devscripts libtool pkg-config libssl-dev libyaml-dev
 ```

 - Fedora / CentOS

 ```
$ sudo yum install git autoconf automake gcc libstdc++-devel gcc-c++ make libtool openssl-devel libyaml-devel
 ```

1. Clone source codes from Github

 ```
$ git clone git@github.com:yahoojapan/k2hdkc.git
$ cd k2hdkc
$ git submodule update --init --recursive
$ git clone --recursive git://github.com/yahoojapan/fullock
$ git clone --recursive git://github.com/yahoojapan/k2hash
$ git clone --recursive git://github.com/yahoojapan/chmpx
 ```

1. Building and installing fullock

 ```
$ cd fullock
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

1. Building and installing k2hash

 ```
$ cd k2hash
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

1. Building and installing chmpx

 ```
$ cd chmpx
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

1. Building and installing k2hdkc and k2hdkclinetool

 ```
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```
