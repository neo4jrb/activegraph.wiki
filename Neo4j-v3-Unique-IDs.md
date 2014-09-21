##  id_property (Primary Key)

The database generates unique IDs and they are accessible from all nodes and relationships using the `neo_id` method. These keys are somewhat volatile and may be reused or change throughout a database's lifetime, so they are unsafe to use within an application.

To work around this, you can define which key should act as primary key on `Neo4j::ActiveNode` classes instead of using the internal Neo4j ids. By default, ActiveNode will generate a unique ID using `SecureRandom::uuid`. The instance methods `id` and `uuid` will both point to this.

You can define a global or per-model generation methods if you do not want to use the default. Additionally, you can change the property that will be aliased to the `id` method. This can be done through `Neo4j::Config`, Rails configuration, or models themselves. For example see [config/application.rb](https://github.com/andreasronge/neo4j/blob/master/example/blog/config/application.rb) or [model](https://github.com/andreasronge/neo4j/blob/master/example/blog/app/models/post.rb)

### UUID

An id can be generated for you and stored as an indexed property.

### Defining your own ID

The `on` parameter tells which method is used to generate the unique id.

```ruby
class Person
  include Neo4j::ActiveNode
  id_property :personal_id, on: :phone_and_name

  property :name
  property :phone

  def phone_and_name
    self.name + self.phone # strange example ...      
  end
end
```

This will always add a unique constraint and index, so you should not do either again within your model.