Example of how to rollback a transaction:

```ruby
Neo4j::Transaction.run do |tx|
   Neo4j::Node.create
   Person.create
   tx.fail
end
```

### API

* [Neo4j::Transaction](http://www.rubydoc.info/github/andreasronge/neo4j-core/Neo4j/Transaction#new-instance_method)
* [Neo4j::Transaction instance](http://www.rubydoc.info/github/andreasronge/neo4j-core/Neo4j/Transaction/Instance)

`Neo4j::Transaction` is implemented in [neo4j-core](https://github.com/andreasronge/neo4j-core).
All operations are automatically wrapped in transactions. (The embedded Java Neo4j API requires most methods to be wrapped in transactions).

### Limitations

* The query api (example `Neo4j::Session.query` or `Person.where`) can only return properties because limitations in the Neo4j Server Rest API (this works in the embedded db).
* Transactions are thread confined and can be nested as ["flat nested transactions"](http://docs.neo4j.org/chunked/milestone/transactions-interaction.html)


