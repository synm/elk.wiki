# 查询方式
##  [Apache Lucene query syntax](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html)
eg: 
`title:(+return +"pink panther")` 
`mod_date:[20020101 TO 20030101]`
##  [Elasticsearch Query DSL](https://www.elastic.co/guide/en/elasticsearch/reference/5.2/query-dsl.html)
eg:
Leaf query clauses `match, term or range`
Compound query clauses `bool or dis_max`

# 匹配方式：
## match 
分词，命中一个或多个
## match_phrase
分词，命中若干个才选中。通过slop参数调节间隔多少单词也算命中。
## multi_match
多字段匹配，命中一个就可以。 需用参数调节命中score
## term
完全匹配不分词. 字段mapping需要设置为不分词，才能匹配上。
eg: 
`"terms" : {
  "country" : ["sg", "cn"],
  "minimum" : 1 
} 
minimum: 最少命中其中几项
`
## bool联合查询
### must 
必须全满足
### should
满足一个就行
### must_not
必须不满足

## query string
支持lucene语法

## prefix
前缀查询
## range
限定from 和 to 范围查询
eg:
`"from": "now-2h", "to": "now+2d"`
## more_like_this / fuzzy_like_this
相似和模糊查询

## multi_match
多字段都满足

# filter
## filter 检索 和query检索的区别
filter BitSet 记录document 是否命中。可以通过加"_cache":true参数缓存这个BitSet。下次相同的filter查询直接从BitSet里找Document。

## and / or filter

## bool filter

## exists / missing filter


