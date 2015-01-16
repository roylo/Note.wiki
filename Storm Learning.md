# Previous note --> [[待整理|Storm Note 0]]

## Setup Local Env
1. Storm 要 run 在 zookeeper 下, 這篇文章很快的可以在 mac 上 setup zookeeper  
[Setup Zookeeper in 5 min on Mac](http://blog.kompany.org/2013/02/23/setting-up-apache-zookeeper-on-os-x-in-five-minutes-or-less/)

## Storm Knowledge
### Topologies
- topology 其實跟 mapReduce job 的意思差不多, 定義了 storm 裡面執行的邏輯, 和 mapReduce job 不同的點在於 topology 是不會停止的, 而 mapReduce 最終會執行完.
- topology 是由一系列的 `spouts` 和 `bolts` 組成的 graph

### Stream
- 一條 stream 是由無數的 tuples 組成
- stream 的 schema 是由 tuples 的 field 中的 names 來定義, tuple 預設可以帶有許多型別, 如  integers, longs, shorts, bytes, strings, doubles, floats, booleans, and byte arrays.
- tuple 亦可以自定 custom types (need custom serializers)
- 每條 stream 在宣告時都需要給一個 id, 不過由於 single stream 太常使用, 如果不寫的話, OutputFieldsDeclarer 會自動給 default id **"default"**

### Tuples
- tuple 是 storm 中的主要資料結構, is a named list of values, 其中每個 value 可以是不同的資料形態
- tuple 提供 helper function 來取資料, 如 getString, getInteger 等, 讓使用者不需要去 cast 型別

### Spouts
- spout 是 topology 的 data source, 一般而言 spout 的 input 是外部資料來源, 並將他們定義 tuple 後 emit 到 topology 中
- spout 可以是 reliable / unreliable
 - **reliable** : 如果 topology process fail, spout 可以重複發送 tuple (replay tuple)
 - **unreliable** : 一旦 emit tuple 之後, spout 就會忘記這個 tuple
- spout 可以發送給多條 stream. 透過 `OutputFieldsDeclarer` 的 `declareStream` method, 並且在 emit 時指定要發送的 stream
- **`nextTuple`** 是 spout 主要的 method, 在 `nextTuple` 中, spout 可以 emit tuple to topology, 或是 return 如果沒有 tuple 需要 emit.
 - `nextTuple` 是**不能 blocking** 的, 因為 storm 呼叫所有的 spout method 在同一條 thread 上
- spout 中另外主要的 method 有 `ack` 和 `fail`
 - `ack` : 當 spout 發現 emit 的 tuple 被 topology 成功 process 之後呼叫
 - `fail` : 當 spout 發現 emit 的 tuple 處理失敗時呼叫
 - `ack` 和 `fail` 只有 reliable spout 會呼叫

### Guaranteeing Message Processing
- Storm 保證所有被 spout emit 出來的 msg 都會被 topology **"fully processed"**
- 何謂 "fully processed" 呢?
 - 例如下圖, 一個 sentence 從 spout emit 出來, 會產生很多 tuple, fully processed 代表 tree 被完全展開, 而且每一個 tuple message 都被處理過.
 - 假設沒有在一段時間內被 fully processed, 該 tuple 就會被判定是 failed. Config.TOPOLOGY_MESSAGE_TIMEOUT_SECS 可以調整 timeout 時間, defaults 是 30 seconds.

![tuple_tree](https://storm.apache.org/documentation/images/tuple_tree.png)

- 每個 spout 發出的 tuple 都會 assign 一個 msgId, 之後用來辨識這個 tuple.
- 當 storm 判定這個 tuple 已經被 fully processed, 會 call spout 的 `ack`, 告知該 tuple 已經被處理完成
- 當 storm 發現 tuple timeout, 則會 call spout 的 `fail`
- storm call `ack` 或 `fail` 會是在產生該 tuple 的同一個 task 上, 不會 call 倒不是產生該 tuple 的 spout task 
- 以 spout source 是 KestrelQueue 為例:
 1. storm 透過 `nextTuple` 跟 spout 要下一個 tuple
 1. 當 storm 從 kestrel 拿出一筆 record, 會把 record state 標注為 "pending", 此時並沒有將 record 從 queue 中移除. 標注為 pending 的 record 不會再發給其他 consumer
 1. 當 storm 成功 fully processed record 之後, spout ack 被 called, 這時才從 kestrel queue 中移除
 1. 若是 storm call fail, 該 record 則重新放回 queue 中
- 如何使用 storm 的 reliability API?
 - 要讓 storm 可以判斷 topology 是否 fully processed, 程式需要做兩件事情
 - 第一個是要告知 storm 當我們在 tuple tree 有了一個新的 link, 這個動作叫做 **anchoring**. 當 emit tuple 的時候, anchoring 可以被自動完成
 - 第二個是當處理完 tuple, 必須要告訴 storm 該 tuple 已經處理完了
 - 讓我們看看一段 sample code
```java
public class SplitSentence extends BaseRichBolt {
        OutputCollector _collector;

        public void prepare(Map conf, TopologyContext context, OutputCollector collector) {
            _collector = collector;
        }

        public void execute(Tuple tuple) {
            String sentence = tuple.getString(0);
            for(String word: sentence.split(" ")) {
                _collector.emit(tuple, new Values(word));
            }
            _collector.ack(tuple);
        }

        public void declareOutputFields(OutputFieldsDeclarer declarer) {
            declarer.declare(new Fields("word"));
        }        
    }
```
上面的 code 指定了 `tuple` 作為 anchored, 所以當 tuple process failed 時, spout 可以 replay 該 tuple.
```java
_collector.emit(new Values(word));
```
如果不指定 anchor, 當 tuple failed 時, 就不會 replay tuple
```java
List<Tuple> anchors = new ArrayList<Tuple>();
anchors.add(tuple1);
anchors.add(tuple2);
_collector.emit(anchors, new Values(1, 2, 3));
``` 
也可以指定多個 tuple 當做 anchored, 當這種 output tuple failed, 會導致多個 tuple 重新 replay
- 所以的 tuple 都必須被 `ack` 或是 `fail`, storm 會在 memory tracking tuple, 如果沒有 ack/fail, 最終會導致 OOM.
- `BaseBasicBolt` 會自動做 anchored, 並在 execute 執行完後 ack