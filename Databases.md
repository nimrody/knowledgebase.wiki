* [Implementing two-phase-commit (2PC) on Elasticsearch](https://alexmarquardt.com/2019/12/05/emulating-transactional-functionality-in-elasticsearch-with-two-phase-commits/)

* [R-tree for spatial index](http://postgis.org/support/rtree.pdf)

* [MSSQL spatial index](https://docs.microsoft.com/en-us/sql/relational-databases/spatial/spatial-indexes-overview?view=sql-server-2017)

* [Database internals course](https://courses.cs.washington.edu/courses/cse444/17wi/)

* [Succint trees in practice](https://users.dcc.uchile.cl/~gnavarro/ps/alenex10.pdf)




* [Topics in advanced data structures](https://news.ycombinator.com/item?id=19780387)

* [Advanced data structures - MIT](https://www.youtube.com/playlist?list=PLUl4u3cNGP61hsJNdULdudlRL493b-XZf)


* [On Disk IO, Part 3: LSM Trees](https://medium.com/databasss/on-disk-io-part-3-lsm-trees-8b2da218496f)

* [Database systems concepts course - Avi Silberschatz](https://www.db-book.com/db6/slide-dir/)

* [Andy Pavlo - database courses](http://www.cs.cmu.edu/~pavlo/)

* [Database internals](https://medium.com/databasss)

* [Algorithms behind modern database systems](https://queue.acm.org/detail.cfm?id=3220266)

* [How RDBMS work](http://coding-geek.com/how-databases-work/)

### Other
* [SQL Server internals book](https://www.sqlserverinternals.com/publications/)

* [SQLite query planner](https://www.sqlite.org/queryplanner.html)

* [Readings in databases - Redbook](http://www.redbook.io/)

* [Course](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYplQRUlrgQKwIAV3es0U6t)

* [Stanford course](https://lagunita.stanford.edu/courses/Engineering/db/2014_1/about) and [here](https://online.stanford.edu/courses/soe-ydatabases-databases)

### Specialized

* [LocustDB - fast analytical](https://github.com/cswinter/LocustDB)

### Postgres

* [Postgres index under the hood](https://news.ycombinator.com/item?id=16244175)

* [pg excercises](https://pgexercises.com/)

* [window functions exercises](https://www.windowfunctions.com/)

* [Hacking postgres](https://www.postgresql.eu/events/pgconfeu2018/sessions/session/2058/slides/96/hackingpg-present.pdf)

### Streaming

* [Apache Gearpump](http://zqhxuyuan.github.io/2017/06/25/2017-06-24-Gearpump/)


### Papers

* [Meir - The theory of relational databases](https://news.ycombinator.com/item?id=19157708)

* [On disk storage](https://www.infoq.com/presentations/storage-algorithms)

* [Algorithms behind modern storage systems](https://news.ycombinator.com/item?id=17079197) and [here](https://queue.acm.org/detail.cfm?id=3220266)

* [Amazon Aurora](http://www.allthingsdistributed.com/files/p1041-verbitski.pdf)

* [Aurora quorum](https://liqul.github.io/blog/assets/Amazon%20Aurora%20Under%20the%20Hood_%20Quorum%20Membership%20_%20AWS%20Database%20Blog.pdf)

* [Aurora paper - avoiding distributed consensus](http://static.tongtianta.site/paper_pdf/bae5b7f2-f232-11e8-bdb9-00163e08bb86.pdf)

* [Serialized transactions in PostgreSQL](https://drkp.net/papers/ssi-vldb12.pdf)

### Distributed databases

* ActorDB

* HyperX

* [FoundationDB](https://www.foundationdb.org/blog/foundationdb-summit-2018-video-roundup/)
* [Using foundationDB for distributed systems](https://www.dataengineeringpodcast.com/foundationdb-distributed-systems-episode-80/)

 

### General notes

* [Explaining transaction isolation levels](https://elliot.land/sql-transaction-isolation-levels-explained)

* [Use the Index Luke](http://use-the-index-luke.com/sql/table-of-contents)

* [Modern SQL](http://modern-sql.com/slides)


### Time series

* [UBer's M3DB](https://eng.uber.com/m3/)


* [KairosDB - Cassandra based](http://kairosdb.github.io/docs/build/html/restapi/Roll-ups.html)

* [metrics - Square frontend to Rackspace Blueflood](https://github.com/square/metrics/wiki/Tutorial)

* [RRD Tool](http://oss.oetiker.ch/rrdtool/doc/rrdcreate.en.html) and [information about rollups](http://rrdtool.vandenbogaerdt.nl/process.php)

* [[Prometheus]]

* [Netflix Atlas](https://github.com/Netflix/atlas/wiki/Overview)

* [Baron Schwartz presentation on building time series database using MySQL](https://www.youtube.com/watch?v=grROVHvMFrQ)

* [Blueflood - Rackspace time series db based on Cassandra and ElasticSearch](http://blueflood.io/). It's rollup service describe [here](https://github.com/rackerlabs/blueflood/wiki/Rollup)

* [Cynaite - Cassandra as a storage backend for Graphite](http://cyanite.io/) -- instead of Whisper

* [Druid](https://github.com/druid-io/druid) - column oriented parallel database for OLAP (backend may be on HDFS or S3)

* [[Clickhouse]]

### Relational

* [[MySQL]]
* [[Postgres]]
* [[SQL Snippets]]

* [[Redshift]]
* [[Mongodb]]

### NoSQL

* [[Elasticsearch]]


* [Redis persistence](http://oldblog.antirez.com/post/redis-persistence-demystified.html)
* Data written to kernel buffers using the write(2) system call (or equivalent) that gives us data safety against process failure.
  Data committed to the disk using the fsync(2) system call (or equivalent)
  that gives us, virtually, data safety against complete system failure like a
  power outage.

* [fsync](http://danluu.com/file-consistency/)

    creat(/dir/log);
    write(/dir/log, “2, 3, [checksum], foo”);
    fsync(/dir/log);
    fsync(/dir);  // fsync parent directory of log file
    pwrite(/dir/orig, 2, “bar”);
    fsync(/dir/orig);
    unlink(/dir/log);

  That should prevent corruption on any Linux filesystem, but if we want to make sure that the file actually contains “bar”, we need another fsync at the end.

    creat(/dir/log);
    write(/dir/log, “2, 3, [checksum], foo”);
    fsync(/dir/log);
    fsync(/dir);
    pwrite(/dir/orig, 2, “bar”);
    fsync(/dir/orig);
    unlink(/dir/log);
    fsync(/dir); 

  That results in consistent behavior and guarantees that our operation
  actually modifies the file after it’s completed, as long as we assume that
  fsync actually flushes to disk. OS X and some versions of ext3 have an fsync
  that doesn’t really flush to disk. OS X requires fcntl(F_FULLFSYNC) to flush to
  disk, and some versions of ext3 only flush to disk if the the inode changed
  (which would only happen at most once a second on writes to the same file,
   since the inode mtime has one second granularity), as an optimization.

  Even if we assume fsync issues a flush command to the disk, some disks ignore
  flush directives for the same reason fsync is gimped on OS X and some versions
  of ext3 – to look better in benchmarks. Handling that is beyond the scope of
  this post, but the Rajimwale et al. DSN ‘11 paper and related work cover that
  issue.
