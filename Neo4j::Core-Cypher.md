“Cypher” is a declarative graph query language that allows for expressive and efficient querying of the graph store without having to write traversals through the graph structure in code. Neo4j.rb provides two ways of using cypher: express queries as Strings or use the Neo4j.rb Cypher DSL.

## Cypher 
The cypher language is described here: [[Neo4j Cypher Docuementation|http://docs.neo4j.org/chunked/snapshot/cypher-query-lang.html]]

```ruby
q = Neo4j._query("START n=node(42) RETURN n")
q.first(:n) #=> the @node
q.columns.first => :n
```
## Cypher DSL

See [[Neo4j#query|http://rdoc.info/github/andreasronge/neo4j-core/Neo4j#query-class_method]] method.
