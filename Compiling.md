DDNet compiles and runs on Windows, Linux and OSX, supports the classical method of building teeworlds with `bam` and we also support building with `cmake`.

## Required libraries
### SQL Build
* libmariadbclient-dev
* libmysqlcppconn-dev
* libboost-dev
### Client Build
* SDL2
* Freetype
* libcurl
* libopus
* libopusfile
* libogg

# Bam
You can get bam from your distros package manager on Linux, from `brew` on OSX or build it from [source](https://github.com/matricks/bam) on all platforms.

    bam configure
    bam client_release
    bam server_release
    bam server_sql_release # SQL build

# CMake
We support both in and out of source builds, the recommended method is building out of source.

    mkdir build && cd build
    cmake .. -DCLIENT=OFF # Server only build
    cmake .. -DMYSQL=ON # SQL Build
    make