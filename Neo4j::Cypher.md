“Cypher” is a declarative graph query language that allows for expressive and efficient querying of the graph store without having to write traversals through the graph structure in code. 


The neo4j-cypher gem makes it possible to generate Cypher query strings from Ruby DSLs.
The cypher language is described here: [[Neo4j Cypher Documentation|http://docs.neo4j.org/chunked/snapshot/cypher-query-lang.html]]
See the RSpecs for more examples [[here|http://github.com/andreasronge/neo4j-cypher/tree/master/spec]]

**Notice**

* The neo4j-cypher gem can be used both from neo4j.rb (see [[Neo4j::Core-Cypher]]) and from the Neo4j rest API, see [[neography|https://github.com/maxdemarzi/neography]]
* Both neography (`Neography.execute_query`) and neo4j-core (`Neo4j.query`) includes methods which also executes the query.


## Content

* [[API|Neo4j::Cypher-API]] - The neo4j-cypher and neography cypher adaptor.
* [[Start|Neo4j::Cypher-Start]] - Starting points in the graph, obtained via index lookups or by element IDs.
* [[Match|Neo4j::Cypher-Match]] - The graph pattern to match, bound to the starting points.
* [[Where|Neo4j::Cypher-Where]] - Filtering criteria.
* [[Return|Neo4j::Cypher-Return]] - What to return.
* [[Mutating|Neo4j::Cypher-Mutating]] - TODO Create,Delete,Set, Foreach
* [[With|Neo4j::Cypher-With]] - TODO Divides a query into multiple, distinct parts.
* [[Examples|Neo4j::Cypher-Examples]] - Some examples

