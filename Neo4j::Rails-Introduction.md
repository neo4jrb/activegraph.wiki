## API

The neo4j gem contains two Rails Active Model compliant classes:

* [Neo4j::Rails::Model](http://rdoc.info/github/andreasronge/neo4j/Neo4j/Rails/Model)
* [Neo4j::Rails::Relationship](http://rdoc.info/github/andreasronge/neo4j/Neo4j/Rails/Relationships)

They also implement a small subset of the Active Record API.
The neo4j gem uses the `neo4j-core`, `neo4j-wrapper` and the `neo4j-cypher` gems.

## Links

* [[Using Neo4j with Rails|http://geekmonkey.org/articles/25-using-neo4j-with-rails-3-2]]
* [[Neo4j.rb Overview|http://www.jayway.com/2012/05/07/neo4j-rb-2-0-an-overview/]] 
* [[Example Application|https://github.com/andreasronge/kvitter]]

### Content

* [[Persistence and Callbacks|Neo4j::Rails-Persistence]]
* [[Find using a Lucene index|Neo4j::Rails-Lucene]]
* [[Relationships|Neo4j::Rails-Relationships]]
* [[Third Party Gems|Neo4j::Rails-Third-Party]]
* [[Scaffolding & Generators|Neo4j::Rails-Scaffolds-&-Generators]]

### Generate a Rails Application

Example of creating a Neo4j Application from scratch:
(make sure you have installed JRuby version >= 1.6.2)

```
 gem install rails
 rails new myapp -m http://andreasronge.github.com/neo4j/rails.rb -O
 cd myapp
 bundle
 rails generate scaffold User name:string email:string
 rails s
 open a webbrowser: http://localhost:3000/users
```

The -O flag above means that it will skip active record.

See [[Neo4j::Rails-Config]] for how to use rails console with write support.