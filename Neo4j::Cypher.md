“Cypher” is a declarative graph query language that allows for expressive and efficient querying of the graph store without having to write traversals through the graph structure in code. 

## Introduction

The neo4j-cypher gem makes it possible to generate Cypher query strings from Ruby DSLs.
The cypher language is described here: [[Neo4j Cypher Documentation|http://docs.neo4j.org/chunked/snapshot/cypher-query-lang.html]]
See the RSpecs for more examples [[here|http://github.com/andreasronge/neo4j-cypher/tree/master/spec]]

**Notice**

* The neo4j-cypher gem can be used both from neo4j.rb (see [[Neo4j::Core-Cypher]]) and from the Neo4j rest API, see [[neography|https://github.com/maxdemarzi/neography]]
* Both neography (`Neography.execute_query`) and neo4j-core (`Neo4j.query`) includes methods which also executes the query.

### Neo4j::Cypher.query

The `Neo4j::Cypher.query` method takes a ruby block as argument and returns an `Neo4j::Cypher::Result` object which can convert it to a string.
Example:

```ruby
Neo4j::Cypher.query do
  node(3) > :r > :x
end.to_s
```

Will generate the following string ```"START v1=node(3) MATCH v2 = (v1)-[:`r`]->(x) RETURN v2"```

### Neo4j::Cypher::Result

The `Neo4j::Cypher::Result` object is returned by the `Neo4j::Cypher.query` method.
As shown in the example above the DSL can automatically generate new variables. In order to know which values are returned use the `return_names` method.

Example: 
```ruby
Neo4j::Cypher.query do
    node(3) > :r > :x
end.return_names
```

It will return the following array: `[:v2]`

### Neography.execute_query

The neo4j-cypher gem includes a small adaptor for the neography gem which makes the following possible:

```ruby
require 'neography'
require 'neo4j-cypher'
require 'neo4j-cypher/neography' #adds a Neography::Rest#execute_cypher method

@neo = Neography::Rest.new
@neo.execute_cypher(n) { |me| me > ':friends' > node > ':friends' > node(:foaf)[:name].ret }['data']
```

See [[this|http://github.com/andreasronge/neo4j-cypher/tree/master/example/neography]] for a complete example.
**Notice that using JRuby is not required !**

### Neo4j.query

Example: 

```ruby
require 'neo4j-core'

q = Neo4j.query{ node(42) }
```

See [[Neo4j::Core-Cypher]]

## Content

* [[Start|Neo4j::Cypher-Start]] - Start nodes and variables
* [[Match|Neo4j::Cypher-Match]] - Navigating and matching relationships
* [[Where|Neo4j::Cypher-Where]] - Filtering matches
* [[Return|Neo4j::Cypher-Return]] - How to specify what to return
* [[Sorting|Neo4j::Cypher-Sorting]] - Sort order and skip result items 
* [[Examples|Neo4j::Cypher-Examples]] - Some examples

