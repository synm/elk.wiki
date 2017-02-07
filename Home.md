
log stash conf test http://grokdebug.herokuapp.com/
elastic doc https://www.elastic.co/guide/index.html

ES：
Node：一个elasticsearch运行的实例，其实就是一个java进程。
Cluster：几个有相同集群名称的节点（Node）
Index：有点象数据库
Type：有点像表
Shard：一个lucene index。每个index都会划分成几个shard。每个shard可能是主shard或者是一个副本(replica)。
在ES中创建索引时（就相当于创建一个数据库），ES会默认为这个数据库创建5个分片，这5个分片都是主分片，每个分片又默认创建一个副本（replica)。当向这个数据库插入记录时，ES会根据内定规则，判断这个记录应该记录到哪个分片上。

再来说说replica。当只有一个es的节点时，默认replica是不存在的，ES只有发现有两台不同IP的ES实例时，才会创建副本（replica)，其实这个副本也算一个shard。内容跟原来的shard完全一样，但是这个副本不会进行插入等操作。

每启动一个ES实例（即java进程）。ES会自动对分片进行重划分。当运行了两个ES实例，ES默认会将分片进行重平衡，比如启动了两个ES实例，则5个分片被不均衡的重分到两个实例上。最终其中一个实例上，有3个主分片。另外一个实例上，有2个主分片。另外还有一套副本，也被均分在这两个实例上，也就是说，两个实例共10个shard。如果你扩展到10个实例，那么，每个实例将只有一个shard。



