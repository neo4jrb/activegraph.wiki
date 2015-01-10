Scope allows you to reuse queries and make them more readable. It is also possible to combine scope queries with declared relationships, e.g. `friends.top_students`, see below.

Neo4j.rb implements scope in a similar way to [ActiveRecord scope](http://guides.rubyonrails.org/active_record_querying.html#scopes)


### Example, parameters

```ruby
class Person
  include Neo4j::ActiveNode
  property :level_num
  scope :level, ->(num){ where(level_num: num)}
end

Person.level(3)
```

### Example, scope chain

```ruby
class Person
  include Neo4j::ActiveNode
  property :name
  property :score
  property :level_num
  has_many :out, :friends, model_class: self
  scope :top_students, -> { where(score: 1000)}
end

# from one person node
a_person.friends.top_students.friends

# from all person nodes
Person.top_students.friends
```


### Example, order

```ruby
class Person
  include Neo4j::ActiveNode
  scope :in_order, ->(identifier){ order("#{identifier}.level_num DESC")}
end
Person.as(:people).in_order(:people)
```

Scope was reworked in the v4 release of the gem. See [this spec](https://github.com/neo4jrb/neo4j/blob/master/spec/e2e/scope_spec.rb) for a good example.