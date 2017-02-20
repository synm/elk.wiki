query_then_fetch 默认方式
先从shard里取排名评分等信息。排序后，再从shard里取实际数据。

query_and_fetch
一次从每个shard里，都取分页后结果。再汇总排序，取最后的页数。
实际数据量是shards数量的倍

dfs_query_then_fetch
预查询每个shard，获取更准确的TF-IDF命中评分
预查询本身会有一个额外的在shard中的轮询，会有性能上的问题（跟索引的大小，shard的数量，查询的频率等）。在大多数情形下，是没有必要的，拥有足够的数据可以解决评分不准的问题。

dfs_query_and_fetch

count(新版本不支持)

scan（新版本不支持）