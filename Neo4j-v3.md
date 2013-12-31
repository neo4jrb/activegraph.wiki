The Neo4j V3 is a complete rewrite and will work on MRI since you can run it using either the Neo4j server or embedded API. The Neo4j embedded API is only available if running on JRuby.

### Usage from Ruby

Installation of Neo4j Server and start server:

```
rake neo4j:install[community-2.0.0,RC1]
rake neo4j:start
```

(The Rake task has been copied from architect4r)


Example, Open a session to the neo4j server database (in IRB for example)

```ruby
  Neo4j::Session.open(:server_db, "http://localhost:7474")
```

After you have created a session you can now use the database, see below.

### Usage from JRuby

On JRuby you can access the database in two different ways: using the embedded db or the server db.

Example, Open a session to the neo4j embedded database (running in the same JVM)

```ruby
  session = Neo4j::Session.open(:embedded_db, '/folder/db')
  session.start
```

## Creating a model

Example:

```ruby
class Post
  include Neo4j::ActiveNode
  property :title
  property :text, default: 'bla bla bla'
  property :score, type: Integer, default: 0

  validates :title, :presence => true
  validates :score, numericality: { only_integer: true }

  index :title

  before_save do
    self.score = score * 100
  end
end
```

## Query

Currently only very limited queries are supported.
We want to support a subset of the ActiveRecord query API, see http://guides.rubyonrails.org/active_record_querying.html

The `ActiveNode` model has two query methods: `find` and `all`

Example, finding all blog nodes having the exact title 'neo4j'

```
Blog.all(title: "neo4j")
```

Example, find one blog node having the exact title 'neo4j.rb v3.0':

```
Blog.find(title: "neo4j")
```

If an index is declared on a property it will try to use the index in order to speed up the search.

Other examples:

```
# Example, find by id
Blog.find(4242)
```


## Inheritance

It works as expected


### Rails Example

See Rails 4 example: https://github.com/andreasronge/neo4j/tree/3.0/example/blog


## Neo4j Core

The neo4j gem uses the neo4j-core gem, see https://github.com/andreasronge/neo4j-core
See https://github.com/andreasronge/neo4j-core/tree/3.0

