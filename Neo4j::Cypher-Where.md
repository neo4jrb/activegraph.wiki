Filtering of a match is done by using the  <tt>==</tt>, <tt>!=</tt>, <tt>not</tt> <tt>\<</tt> operators on nodes and relationship.


Example: to find my friends who are older then 30 years old

```ruby
node(42).as(:me) > :friends > (node[:age] > 32)
```
Which generates ```START me=node(42) MATCH v2 = (me)-[:`friends`]->(v1) WHERE v1.age > 32 RETURN v2```


## Boolean Operations

You can use the bit operators <tt>&</tt>, <tt>|</tt>  as boolean operators AND and OR and the <tt>!</tt> operator (in ruby < 1.9 use the `not` method)

Example: 

```ruby
n=node(3, 1)
(n[:age] < 30) & ((n[:name] == 'foo') | (n[:size] > n[:age]))
n
```

Which will generate: `START v1=node(3,1) WHERE (v1.age < 30) and ((v1.name = \"foo\") or (v1.size > v1.age)) RETURN v1`

Alternative, using the `where` method and a ruby block.

```ruby
node(3,1).where{|n| (n[:name] == 'foo') | (n[:size] > n[:age]) } } 
```
Generates:
```
START v1=node(3,1) WHERE (v1.name = "foo") or (v1.size > v1.age) RETURN v1
```

### Optional Properties

If a property does not exist in will raise an exception if it's used.

An example using a property (`desc`) which may not exist.

```ruby
node(3,4)[:desc?] == 'hello'
```

Same as `START v1=node(3,4) WHERE v1.desc? = "hello" RETURN v1`

### Checking if an property exists

Use the `property?` method.

Return only nodes which has property `belt`

```ruby
node(3, 1).property?(:belt)
```


## Predicates

Predicates are boolean functions that return true or false for a given set of input. 
They are used to filter out subgraphs in paths or in property arrays.

### none?

Returns true if the predicate holds for no element in the iterable.

Example

```ruby
(node(3)>'*1..3'>:b).nodes.none? { |x| x[:age] == 25 }
```

Same as 

```
START v2=node(3) MATCH v1 = (v2)-[*1..3]->(b) WHERE none(x in nodes(v1) WHERE x.age = 25) RETURN nodes(v1)
```

### single?

Returns true if the predicate holds for exactly one of the elements in the iterable.

### all?

Tests whether a predicate holds for all element of this iterable collection.

### any?

Tests whether a predicate holds for at least one element of this iterable collection.

#### Regular Expression

It uses normal Ruby syntax.

Example: `node(:x)[:desc] =~ /hej/`

### Mixing Match and Where

The DSL will take care of what is a match and what is a where clause.
That means you can write queries like this:

```ruby
node(1) > (rel(:knows)[:since] > 1994) > (node(:other)[:name] == 'foo'); :other
```

Which is same as :
```
START n0=node(1) MATCH (n0)-[v1:`knows`]->(other) WHERE v1.since > 1994 and other.name = "foo" RETURN other
```

### Match with WHERE and WHERE_NOT

Cypher allows you to have a match in a where clause, example:

```
START n0=node(1),interest=node(7) MATCH (n0)<--(person) WHERE (person)-->(interest) RETURN person
```

Use *where* and *where_not* on nodes to achieve the same thing, example

```ruby
node(1) << node(:person).where{|p| p >> node(7).as(:interest)}; :person
```

The `p` argument is the the node(:person) object. 

Example:

```ruby
Neo4j.query { a=node(3); b = node(2); ret a[:age], b[:age], (a[:age] - b[:age]).abs}
# same as START n0=node(3),n1=node(2) RETURN n0.age,n1.age,abs(n0.age - n1.age)
# instead or ret you can simply return an array
```

