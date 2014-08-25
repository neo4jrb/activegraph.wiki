Example of how to rollback a transaction:

```ruby
Neo4j::Transaction.run do |tx|
   Neo4j::Node.create
   Person.create
   tx.fail
end
```

### API


* [Neo4j::Transaction YARD](http://andreasronge.github.io/neo4j-core/doc/Neo4j/Transaction.html)
* [Neo4j::Transaction Core Wiki](https://github.com/andreasronge/neo4j-core/wiki/Transaction)

