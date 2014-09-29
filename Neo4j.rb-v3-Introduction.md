Neo4j.rb 3.0 is an ActiveRecord replacement for Rails supporting Neo4j 2.1+.

Compared to Neo4j.rb 2.x, 3.0 is a complete rebuild that boasts support for Ruby MRI using the Neo4j REST endpoint, a smaller and simpler codebase, improved Cypher Query DSL, and a more ActiveRecord-like feel. Neo4j embedded is still supported for those seeking its performance benefits under JRuby and the Neo4j embedded traversal API. See the Setup section for configuration.

### Neo4j-core

Neo4j.rb uses [neo4j-core](https://github.com/neo4jrb/neo4j-core) for database communication, its Cypher DSL, and many of its basic methods and classes. Please see that gem's README for more information, as familiarity with it will be helpful as you learn this gem.