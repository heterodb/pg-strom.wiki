Better insallation coming soon, this worked as of 2015/03/12 (you may need to add /usr/local/pgsql/bin to your path for pg_config/pg_ctl to work):
```
apt-get install -y libreadline-dev bison flex
git clone https://github.com/pg-strom/devel.git pg-strom
git clone https://github.com/kaigai/sepgsql.git
wget http://developer.download.nvidia.com/compute/cuda/6_5/rel/installers/cuda_6.5.14_linux_64.run
./cuda_6.5.14_linux_64.run
cd sepgsql
git checkout -b custom_join origin/custom_join
./configure --enable-debug
make && make install
cd ..
cd pg-strom
make && make install
mkdir /data/ts_pg95
chown postgres:postgres /data/ts_pg95
su postgres
pg_ctl initdb -D /data/ts_pg95

vi /data/ts_pg95/postgres.conf:
share_preload_libraries = '$libdir/pg_strom'
shared_buffers = (SIZE TO HOLD YOUR DB)MB

pg_ctl -D /data/ts_pg95 start
psql
CREATE EXTENSION pg_strom;
CREATE TABLE rtbl (
               a int,
               b int,
               t text,
               x float,
               y float
           );

INSERT INTO rtbl (SELECT code AS a, (code * 100 * random())::int % 57 AS b,
                             md5(code::text) || ' is check sum of code: ' || code AS d,
                             1000 * random() AS x, 1000 * random() AS y
                             FROM generate_series(1,10000000) code);
\timing
SELECT COUNT(*) FROM rtbl WHERE sqrt((x-256)^2 + (y-128)^2) < 40;
set pg_strom.enabled = on;
SELECT COUNT(*) FROM rtbl WHERE sqrt((x-256)^2 + (y-128)^2) < 40;
#to see it is working / the time difference.
```