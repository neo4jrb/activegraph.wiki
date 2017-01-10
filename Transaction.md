This documentation has been moved to [readthedocs](http://neo4jrb.readthedocs.io/)

<!--

Example of how to rollback a transaction:

```ruby
Neo4j::Transaction.run do |tx|
   Neo4j::Node.create
   Person.create
   tx.mark_failed
end
```

Or:

```ruby
begin
  tx = Neo4j::Transaction.new
  # your code
rescue MyErrorClass
  tx.mark_failed
ensure
  tx.close
end
```

When version 3.0 of this gem was released, there were limitations that prevented full transactional endpoint support with Neo4j Server. These were resolved in neo4j-core 3.0.1.

### API


* [Neo4j::Transaction class YARD](http://andreasronge.github.io/neo4j-core/doc/Neo4j/Transaction.html)
* [Neo4j::Transaction instance YARD](http://andreasronge.github.io/neo4j-core/doc/Neo4j/Transaction/Instance.html)
* [Neo4j::Transaction Core Wiki](https://github.com/andreasronge/neo4j-core/wiki/Transaction)

-->