* [Curated list of resources](https://github.com/miku/awesome-elasticsearch)

#### Running in production

* [Circuit breakers](https://www.elastic.co/guide/en/elasticsearch/reference/current/circuit-breaker.html) and [here](https://hackernoon.com/how-we-stopped-memory-intensive-queries-from-crashing-amazon-elasticsearch-2b6303a4c6bd)

#### Development / internals

* [Running in debugging mode under IntelliJ IDEA](https://www.elastic.co/blog/how-to-debug-elasticsearch-source-code-in-intellij-idea)

#### Performance

* Check cache performance

      curl 'localhost:9200/*/_stats?filter_path=indices.**.query_cache'
      curl 'localhost:9200/*/_stats?filter_path=indices.**.request_cache'

* May want to enable [eager global ordinals generation](https://www.elastic.co/guide/en/elasticsearch/reference/master/eager-global-ordinals.html)
  otherwise they are lazely generated when needed -- this affects the first query.
  

#### Setup

1. Stop the event senders
1. Delete the index `curl -XDELETE kibana.tensera.net:9200/monitor`
1. Create the mapping by running `sh monitor/config/ElasticSearchConfigs.sh`
1. Start the event senders and wait for a few events to accumulate
1. Enter Kibana management and delete the index. Create a new index `monitor` with `timeInSeconds` as the time field (should be in the dropbox given by Kibana)

#### Advice

* [Routing, aliases, handling multitenant apps](https://stackoverflow.com/questions/23123203/elasticsearch-routing-vs-indexing-for-query-performance)
* [Blackbelt elasticsearch](https://www.bencode.net/elastic/2019/03/27/elastic-blackbelt/)
* [Lab training](http://www.ponybai.com/elastic/instructions2/labs.html)
* [Bulk ingestion](https://www.loggly.com/blog/nine-tips-configuring-elasticsearch-for-high-performance/)
* [Optimizations advice](https://www.elastic.co/guide/en/elasticsearch/reference/current/tune-for-indexing-speed.html)
* [Rollups](https://jolicode.com/blog/using-rollup-to-merge-old-logs-with-elasticsearch-6-3) and [documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/rollup-getting-started.html)
* [Ebay optimization advice](https://www.ebayinc.com/stories/blogs/tech/elasticsearch-performance-tuning-practice-at-ebay/)

#### Tools

* [esbulk - fast bulk loading](https://github.com/miku/esbulk)

* [estab - fast export to CSV](https://github.com/miku/estab) or just this [small elasticsearch2csv script](https://github.com/maozza/helpers-scripts/blob/master/elasticsearch2csv.py)


#### Scripts
* [Introduction to Elasticsearch scripting](https://qbox.io/blog/introduction-to-elasticsearch-scripting)


#### Installation

* RPMS: [elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/rpm.html) and [kibana](https://www.elastic.co/guide/en/kibana/current/rpm.html)

* [Scaling Elasticsearch](https://qbox.io/blog/launching-and-scaling-elasticsearch)

* Remove all indices except `.kibana`:

      curl 'http://localhost:9200/_cat/indices'|grep -iv kibana|cut -d' ' -f3 |xargs  -n1 -I{}  curl  -XDELETE  http://localhost:9200/{}

### Starting as an upstart service:

* ElasticSearch upstart script (/etc/init/elasticsearch.conf)

      description     "ElasticSearch service"
    
      start on (net-device-up
                and local-filesystems
                and runlevel [2345])
    
      stop on runlevel [016]
    
      respawn
    
      respawn limit 10 30
    
      # NB: Upstart scripts do not respect
      # /etc/security/limits.conf, so the open-file limits
      # settings need to be applied here.
      limit nofile 92000 92000
    
      exec sudo -u elasticsearch /usr/share/elasticsearch/bin/elasticsearch  -Edefault.path.home=/usr/share/elasticsearch -Edefault.path.logs=/var/log/elasticsearch -Edefault.path.data=/var/lib/elasticsearch -Edefault.path.conf=/etc/elasticsearch

* Delete documents and clean index

      curl -X POST localhost:9200/store_2019.08.22/_delete_by_query -H "Content-Type: application/json" -d '{"query": { "match_all" : {}}}'
      curl -XPOST localhost:9200/store_2019.08.22/_forcemerge?only_expunge_deletes=true


* Delete old documents

      curl -X POST localhost:9200/store_2019.11.11/_delete_by_query -H "Content-Type: application/json" -d ' {"query": { "range" : { "__timestamp": { "lte": 1573603200000 } } } }'

* List all indices

      curl 'kibana.tensera.net:9200/_cat/indices?v'

* List all mappings in an index

      curl "$DDD/monitor/_all/_mapping?pretty"

* List all aliases

      curl localhost:9200/_cat/aliases


* Query specific mapping type in an index:

      curl -XPOST "$DDD/monitor/FetchStatsSummaryMetric/_search?pretty"|


* Search for specific field (note that Amit uses camelCase)

      curl  "$DDD/monitor/FetchStatsSummaryMetric/_search?q=userId:79efb2b78720987e"

* Search using a full Lucene query:

      GET /monitor/FetchStatsSummaryMetric/_search
      {
        "query": {
            "bool" : {
                "must" : {
                    "query_string" : {
                        "query" : "userId:505*"
                    }
                }
            }
        }
      }

* [Query DSL syntax](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html)

* [Lucene queries from Kibana](https://www.timroes.de/elasticsearch-kibana-queries-in-depth-tutorial)

* List all records

      curl 'http://localhost:9200/foo/_search?q=*:*&size=1000'

* Check index settings (read only index)

      curl localhost:9200/_settings

* Release all indexes from read-only mode:

      curl -H 'content-type:application/json' -X PUT 'localhost:9200/*/_settings' -d '{"index" : {"blocks":{"read_only_allow_delete" : "false"}}}'


* Aggregations (see [here](http://blog.ulf-wendel.de/2016/aggregation-features-elasticsearch-vs-mysql-vs-mongodb/)) and [here - elasticsearch aggregations for analytics](https://qbox.io/blog/elasticsearch-aggregations-for-analytics)

      // max over all records
      GET /monitor/FetchStatsSummaryMetric/_search
      {
        "size": 0,
    
        "query": {"match_all": {}},
    
        "aggs" : {
          "by_user" :  {
            "max" : {"field" : "numOfGcmsReceived" }
          
          }
        }
      }


      // approximate distinct count (hyperloglog, can specify precision)
      GET /monitor/FetchStatsSummaryMetric/_search
      {
        "size": 0,
     
        "query": {"match_all": {}},
    
        "aggs" : {
          "by_user" :  {
            "cardinality" : {"field" : "userId" }
          
          }
        }
      }

    Count documents per user

    GET /monitor/FetchStatsSummaryMetric/_search
    {
      "size": 0,
    
      "query": {"match_all": {}},
    
      "aggs" : {
        "by_user" :  {
           "terms" : { "field" : "userId" } 
          
        }
      }
    }


* Get last written document

      curl -H 'content-type: application/json' localhost:9200/*/_search -d' { "size": 1, "sort": { "__timestamp": "desc"}, "query": { "match_all": {} } } ' |jq .


* Get last written document for the netlight pipeline

      curl -H 'content-type: application/json' localhost:9200/*/_search -d' { "size": 1, "sort": { "__timestamp": "desc"}, "query": { "term": { "_appId" : { "value":"nlipfixfile" } } } }' |jq .

* Turn on the slow log and set the threshold

      curl -X PUT -H 'content-type: application/json' localhost:9200/_settings -d ' {"index.search.slowlog.threshold.query.info": "1ms"} '

* Set max number of buckets

        curl -X PUT -H 'content-type: application/json' localhost:9200/_cluster/settings -d ' {"transient" :{"search.max_buckets": "10000"}} '

* Disable auto index creation

      curl -X PUT "localhost:9200/_cluster/settings?pretty" -H 'Content-Type: application/json' -d'
      {
       "persistent": {
           "action.auto_create_index": "false"
       }
      }'

* [[Pipeline aggregations]]


* [Logz Guide to ElasticSearch](http://logz.io/learn/complete-guide-elk-stack/)

### Tools

* [BigDesk ElasticSearch cluster monitoring](http://bigdesk.org/)

* [GEM for data definition](https://github.com/appbaseio/gem)

* [Awesome ElasticSearch](https://github.com/dzharii/awesome-elasticsearch)

* [Dejavu](https://github.com/appbaseio/dejavu)

### Plugins development

* [Plugin Resources](https://github.com/elastic/kibana/wiki/Plugin-Resources)

  * [Building plugins Presentation](https://www.elastic.co/elasticon/conf/2016/sf/how-to-build-your-own-kibana-plugins)
  * [More on plugins](https://www.timroes.de/2015/12/02/writing-kibana-4-plugins-basics/)

* [Kibana Plugin Generator](https://github.com/elastic/generator-kibana-plugin)

* [X-Pack plugins](https://www.elastic.co/guide/en/x-pack/current/index.html)

* [Simple authentication module for Kibana](https://github.com/elasticfence/kibana-auth-plugin)

* [Kibana Auth Plugin](https://github.com/elasticfence/kibana-auth-plugin)

* [Kibana Log viewer Plugin](https://github.com/sivasamyk/logtrail)

* [Search guard authentication](https://github.com/floragunncom/search-guard)

### Internals

* [Elasticsearch from bottom up](https://www.elastic.co/blog/found-elasticsearch-from-the-bottom-up)

### Lucene

* [Lucene basic concepts](https://www.alibabacloud.com/blog/analysis-of-lucene---basic-concepts_594672)
* [Lucene indexwriter in depth](https://www.alibabacloud.com/blog/lucene-indexwriter-an-in-depth-introduction_594673?spm=a2c65.11461447.0.0.51317c47AhVa0m)
* [docvalues](https://blog.trifork.com/2011/10/27/introducing-lucene-index-doc-values/) -- Note that docvalues are enabled by default in Elasticsearch.
* [Docvalues](https://www.elastic.co/blog/support-in-the-wild-my-biggest-elasticsearch-problem-at-scale)
* [Docvalues deep dive](https://www.elastic.co/guide/en/elasticsearch/guide/current/_deep_dive_on_doc_values.html)
* [Lucene file formats](https://lucene.apache.org/core/2_9_4/fileformats.html)
* [clue - lucene index file viewer](https://github.com/javasoze/clue)
