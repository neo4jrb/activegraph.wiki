## Sorting

Sorting can be done using the <tt>asc</tt> and <tt>desc</tt> methods.

```ruby
Neo4j.query { n=node(3, 1, 2); ret(n, n[:name]).asc(n[:name], n[:age]) }
# same as START n0=node(3,1,2) RETURN n0,n0.name ORDER BY n0.name, n0.age
# instead or ret you can simply return an array
```

## Skip

TODO

