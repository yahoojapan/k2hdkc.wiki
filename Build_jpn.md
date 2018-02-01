# ビルド方法 [![To English](jp.png "Build")](Build)
k2hdkc、および k2hdkclinetool をビルドする方法を説明します。

1. 事前環境
 - Debian / Ubuntu
 ```
$ sudo aptitude update
$ sudo aptitude install git autoconf autotools-dev gcc g++ make gdb dh-make fakeroot dpkg-dev devscripts libtool pkg-config libssl-dev libyaml-dev
 ```
 - Fedora / CentOS
 ```
$ sudo yum install git autoconf automake gcc libstdc++-devel gcc-c++ make libtool openssl-devel libyaml-devel
 ```

1. clone
 ```
$ git clone git@github.com:yahoojapan/k2hdkc.git
$ cd k2hdkc
$ git submodule update --init --recursive
$ git clone --recursive git://github.com/yahoojapan/fullock
$ git clone --recursive git://github.com/yahoojapan/k2hash
$ git clone --recursive git://github.com/yahoojapan/chmpx
 ```

2. ビルド、インストール：fullock
 ```
$ cd fullock
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

3. ビルド、インストール：k2hash
 ```
$ cd k2hash
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

4. ビルド、インストール：chmpx
 ```
$ cd chmpx
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

6. ビルド、インストール：k2hdkc / k2hdkclinetool
 ```
$ ./autogen.sh
$ ./configure --prefix=/usr
$ make
$ sudo make install
 ```

