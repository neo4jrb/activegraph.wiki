## Neo4j.rb Roadmap

There are many features planned for 3.0 and beyond. In no particular order and in no way inclusive:

* Eager loading of relationships.
* Improved cypher query response `return` clauses. (`Student.find(35)` should generate Cypher ending with a `return` clause that specifies the specific properties we want from the node.)
* Targeting read/write operations to appropriate sessions in high-availability.
* Remove `_classname` property requirement. (Already underway!)

You may find others in [Issues](https://github.com/neo4jrb/neo4j/issues).