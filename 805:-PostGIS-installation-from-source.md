
```
# dnf install epel-release
# dnf install proj-devel
# dnf install geos-devel
# dnf install libxml2-devel
# dnf install protobuf-c-devel
# dnf install poppler
# dnf install gdal gdal-devel --enablerepo='powertools'

(*) Note that poppler in CentOS8-Stream is too latest, thus we had to download the packages from CentOS 8 repository manually.

$ git checkout https://github.com/postgis/postgis
$ cd postgis
$ git checkout --track origin/stable-3.1
$ ./autogen.sh
$ ./configure --with-pgconfig=/usr/local/pgsql-12/bin/pg_config
$ make -j 8
$ make install
```


