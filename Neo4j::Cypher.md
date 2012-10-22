“Cypher” is a declarative graph query language that allows for expressive and efficient querying of the graph store without having to write traversals through the graph structure in code. 


The neo4j-cypher gem makes it possible to generate Cypher query strings from Ruby DSLs.
The cypher language is described here: [[Neo4j Cypher Documentation|http://docs.neo4j.org/chunked/snapshot/cypher-query-lang.html]]. See the RSpecs for more examples [[here|http://github.com/andreasronge/neo4j-cypher/tree/master/spec]] or the [[Neo4j Cypher DSL blog|http://www.jayway.com/2012/10/04/the-cypher-ruby-dsl-for-the-neo4j-graph-database/]]


## Content

* [[API|Neo4j::Cypher-API]] - The neo4j-cypher and neography cypher adaptor.
* [[Start|Neo4j::Cypher-Start]] - Starting points in the graph: `node`, `rel`, `query`, `lookup`
* [[Match|Neo4j::Cypher-Match]] - The graph pattern to match, bound to the starting points, e.g. `outgoing`, `<=>`
* [[Where|Neo4j::Cypher-Where]] - Filtering criteria, e.g. `&`, `==`
* [[Return|Neo4j::Cypher-Return]] - What to return and aggregate, e.g. `ret`
* [[Functions|Neo4j::Cypher-Functions]] - Predicates, Scalar functions and Aggregated functions, e.g. `any?`, `extract`
* [[Aggregation|Neo4j::Cypher-Aggregation]] Cypher offers aggregation, much like SQL’s GROUP BY, e.g. `count`
* [[Sorting|Neo4j::Cypher-Sorting]] Sorting `desc`, `asc`, `skip` and `limit`
* [[With|Neo4j::Cypher-With]] - Divides a query into multiple, distinct parts. Create, Delete, Update, e.g. `with`
* [[Examples|Neo4j::Cypher-Examples]] - Some examples

## Why ?

Why should I write my queries using the neo4j-cypher DSL instead of using original cypher syntax ?

*My Answer 1* Better readablity for (ruby) programmers, which means easier to understand and write queries.

### Why is the neo4j-cypher DSL more readable ?

For example: Find my friends I got since 1994 using the original cypher language:

```
  START me=node(1) 
  MATCH (me)-[friend_rel:`friends`]->(friends) 
  WHERE (friend_rel.since = 1994) 
  RETURN friends
```


Instead of relying on a strict order of the clauses (`START`, `MATCH`, `WHERE` ...)
and having to use variables (me and friends) you can write it like this:

```ruby
  node(1).outgoing(rel(:friends).where{|r| r[:since] == 1994})
```

This is more or less plain english (for me), navigate from node(1) outgoing relationships friends where friends since property is equal 1994.
Remember just like ruby, the last value evaluated is the return value which means it will return your friend.

Another way if you want to write it in many lines and using Ruby variables:

```ruby
  me = node(1)
  friend_rel = rel(:friends)
  friend = node
  match { me > friend_rel > friend }
  where { friend_rel[:since] == 1994 }
  ret friend
```

Or using `>` operator and flagging what to return with the `ret` method.
```ruby
  node(1) > (rel(:friends)[:since] == 1994) > node.ret
```

The Ruby DSL gives you the control how best to express queries using Ruby syntax.

*Answer 2*

Because it's a bit similar to the neo4j.rb syntax.

For example, counting my friends:

```ruby
node(1).outgoing(:friends).count 
```

**Notice**

* The neo4j-cypher gem can be used both from neo4j.rb (see [[Neo4j::Core-Cypher]]) and from the Neo4j rest API, see [[neography|https://github.com/maxdemarzi/neography]]
* Both neography (`Neography.execute_query`) and neo4j-core (`Neo4j.query`) includes methods which also executes the query.
