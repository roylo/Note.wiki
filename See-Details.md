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

## TBD