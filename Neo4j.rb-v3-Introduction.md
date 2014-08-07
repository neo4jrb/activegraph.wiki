Neo4j.rb 3.0 is an ActiveRecord replacement for Rails supporting Neo4j 2.1+.

Compared to Neo4j.rb 2.x, 3.0 is a complete rebuild that boasts support for Ruby MRI using the Neo4j REST endpoint, a smaller and simpler codebase, improved Cypher Query DSL, and a more ActiveRecord-like feel. Neo4j embedded is still supported for those seeking its performance benefits under JRuby and the Neo4j embedded traversal API. See the Setup section for configuration.

### Neo4j-core

Please read the [neo4j-core](https://github.com/andreasronge/neo4j-core) README.
The neo4j gem uses the neo4j-core gem. Neo4j gem provides an active model compliant api which means it will work great together with rails. Neo4j-core gem contains many useful methods and classes.