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
分词，命中若干个才选中。通过slop参数调节少命中多少个也能出。
## multi_match
多字段匹配，命中一个就可以。 需用参数调节命中score
## term
完全匹配不分词. 字段mapping需要设置为不分词，才能匹配上。
## bool联合查询
### must 
必须全满足
### should
满足一个就行
### must_not
必须不满足
