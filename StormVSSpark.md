之前有需要稍微 survery 了一下, 記錄在這裡

- Storm: https://storm.apache.org/
- Spark: https://spark.apache.org/

## Related Links:
1. http://www.zdatainc.com/2014/09/apache-storm-apache-spark/
1. http://www.zdatainc.com/2014/08/real-time-streaming-apache-spark-streaming/
1. http://www.zdatainc.com/2014/07/real-time-streaming-apache-storm-apache-kafka/
1. http://xinhstechblog.blogspot.tw/2014/06/storm-vs-spark-streaming-side-by-side.html

# Strom:
- task-parallelism
> In a multiprocessor system, task parallelism is achieved when each processor executes a different thread (or process) on the same or different data. The threads may execute the same or different code. In the general case, different execution threads communicate with one another as they work. Communication usually takes place by passing data from one thread to the next as part of a workflow.
   Task parallelism emphasizes the distributed (parallelized) nature of the processing (i.e. threads), as opposed to the data (data parallelism). 
    
- true stream processing engine that can do micro-batching


# Spark:
- data parallelism
> data parallelism is achieved when each processor performs the same task on different pieces of distributed data. In some situations, a single execution thread controls operations on all pieces of data. In others, different threads control the operation, but they execute the same code.
  Data parallelism emphasizes the distributed (parallelized) nature of the data, as opposed to the processing (task parallelism). Most real programs fall somewhere on a continuum between task parallelism and data parallelism.
    
- a batch processing engine which micro-batches, but cannot perform streaming in the strictest sense

# Installation / Administration

Installation of both Apache Spark and Apache Storm are relatively straight forward. Spark may be simpler in some regards, however, since it technically does not need to be installed to function on YARN or Mesos clusters. The Spark application will just require the Spark assembly be present in the CLASSPATH.

Storm, on the other hand, requires ZooKeeper to be properly installed and running on top of the regular Storm binaries that must be installed. Furthermore, like ZooKeeper, Storm should run undersupervision; installation of a supervisor service, e.g., supervisord, is recommended.

### Processing Models
Comparing Apache Storm and Apache Spark’s Streaming, turns out to be a bit challenging. One is a true stream processing engine that can do micro-batching, the other is a batch processing engine which micro-batches, but cannot perform streaming in the strictest sense.

# Side by Side Comparison
|                                  | Strom                                                                            | Spark                                                                         |
|----------------------------------|----------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| processing model                 | record-at-a-time                                                                 | micro batches                                                                 |
| latency                          | sub-second                                                                       | few seconds                                                                   |
| API                              | java (others *)                                                                  | java, scala, python (v1.2)                                                    |
| fault tolerance                  | at-least-once * may configure to at-most-once * exactly-once (transaction storm) | exactly-once                                                                  |
| parallel model                   | task-parallelism                                                                 | data-parallelism                                                              |
| reliability                      | storm process run under supervisionstate  management by zookeeper                | Use resource manager : mesosYARN(hadoop 2.*) its stand alone resource manager |
| special                          |                                                                                  | - in memory data storage                                                      |
| batch processing                 | strom trident (micro-batches)                                                    | spark streaming (micro-batches) spark                                         |
| production use                   | twitter since 2011(many other companies)                                         | sharethrough since 2013                                                       |
| commit velocity (2014/09)        | 130+                                                                             | 340+                                                                          |
| issue raised per month (2014/08) | 45+                                                                              | 500+                                                                          |
| contributor size(2014/08)        | 16                                                                               |  94                                                                           |
|                                  |                                                                                  |                                                                               |