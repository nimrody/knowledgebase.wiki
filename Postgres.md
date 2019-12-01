### Internals

* [HN links](https://news.ycombinator.com/item?id=18950460)

* [Introduction to hacking Postgres](http://www.neilconway.org/talks/hacking/)

* [Introduction to Postgres Physical Storage](http://rachbelaid.com/introduction-to-postgres-physical-storage/)

* [Postgres Internals](http://momjian.us/main/writings/pgsql/internalpics.pdf) and [here](http://www.interdb.jp/pg/index.html)

* [Postgres internals talk](http://momjian.us/main/presentations/internals.html)
* [Postgres MVCC](http://momjian.us/main/writings/pgsql/internalpics.pdf)
* [Postgres MVCC presentation](https://momjian.us/main/writings/pgsql/mvcc.pdf)

* [Postgres transactions implementation](https://brandur.org/postgres-atomicity)

* [Writing a foreign data wrapper](http://joneisen.me/tech/2015/11/20/postgresql-foreign-data-wrapper-c.html)

### Using

* [Postgres Exercises](https://www.pgexercises.com/)

* [Postgres tips for time series queries](http://no0p.github.io/postgresql/2014/05/08/timeseries-tips-pg.html)


* Show config file location `SHOW config_file;`

* `pg_hba.conf` for password authentication (local entries are for unix
  sockets, host are for tcp access). You need to access the database using
  `psql -h127.0.0.1 -Uuser --password`

    local   all             postgres                                peer                                                                                                         
    local   all             all                                     peer                                                                                                         
    host    all             all             127.0.0.1/32            md5                                                                                                          
    host    all             all             ::1/128                 md5   
    local    all            all                                     md5   
    

* Command line password: `PGPASSWORD=xxxx psql -U username databasename` or `psql postgresql://user:password@host/dbname`

### Use cases

* [Algolia - building realtime analytics using citus extension and rollup tables](https://blog.algolia.com/building-real-time-analytics-apis/)
