### Optimized Methods
A few enumerable methods have been optimized for Neo4j to move behavior to the server. They all work as instance methods on associations and QueryProxy objects but also classes. These include:

* count

Also accepts a parameter of `:distinct` to count distinct nodes. Works on classes and QueryProxy chains.
```ruby
s = Student.first
s.lessons.count
=> 3
s.lessons.count(:distinct)
=> 1
s.lessons.students.where(age: '21').count
=> 12
```

* include?

`include?` expects a node.

```ruby
Student.include?(s)
=> true
s.lessons.teachers(:t, :r).where(r: {since: 2001}).include?(a_teacher)
=> true
```
* exists?

`exists?` runs with or without a parameter, which is expected to be a neo_id. It is mostly used with queries to determine whether any nodes match a given condition.
```ruby
s.lessons.teachers(:t, :r).where(r: { since: 2001 }).exists?
=> true
```