Include in your gemfile:

```
# for rubygems
gem install 'neo4j'
# for master, is stable 99.9% of the time:
gem install 'neo4j', github: 'neo4jrb/neo4j'
```

### Usage from Ruby

Installation of Neo4j Server and start server:

```
rake neo4j:install[community-2.1.5]
rake neo4j:start
```

Example, Open a session to the neo4j server