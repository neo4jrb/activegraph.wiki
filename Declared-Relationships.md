### has_many

A `has_many` declaration is used to generate accessor methods for traversing relationships as well as creating new relationships.

The first argument of the `has_many` is the name of the method that will be generated.

Example:

```ruby
class Person
  include Neo4j::ActiveNode
  has_many :friends
end
```

This will generate a friends method on the Person class so that we can create new relationships between two nodes like this:

```ruby
p = Person.create
p.friends << Person.create  # by default it creates an outgoing relationship of type friends
```

This could also be achieved without using the accessor method, example

```ruby
p = Person.create
# example 1
p.outgoing(:friends) << Person.create

# example 2
# See http://www.rubydoc.info/github/andreasronge/neo4j-core/Neo4j/Node#create_rel-instance_method
p.create_rel(:friends, Person.create, {}) # last argument is the properties of the relationship
```