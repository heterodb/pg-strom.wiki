
```
# dnf install epel-release
# dnf install proj-devel
# dnf install geos-devel
# dnf install libxml2-devel
# dnf install protobuf-c-devel
# dnf install poppler

-- For CentOS
# dnf install gdal gdal-devel --enablerepo='powertools'

-- For RHEL8
# subscription-manager repos --enable codeready-builder-for-rhel-8-x86_64-rpms
# dnf install gdal gdal-devel

$ git checkout https://github.com/postgis/postgis
$ cd postgis
$ git checkout --track origin/stable-3.1
$ ./autogen.sh
$ ./configure --with-pgconfig=/usr/local/pgsql-12/bin/pg_config
$ make -j 8
$ make install
```
