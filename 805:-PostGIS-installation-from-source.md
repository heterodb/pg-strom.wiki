
```
# dnf install epel-release
# dnf install proj-devel
# dnf install geos38-devel
# dnf install libxml2-devel
# dnf install protobuf-c-devel
# dnf install poppler
# dnf install gdal30 gdal30-devel

$ git checkout https://github.com/postgis/postgis
$ cd postgis
$ git checkout --track origin/stable-3.1
$ ./autogen.sh
$ ./configure --with-pgconfig=/usr/local/pgsql-13/bin/pg_config \
              --with-geosconfig=/usr/geos38/bin/geos-config \
              --with-gdalconfig=/usr/gdal30/bin/gdal-config
$ make -j 8
$ make install
```
