## Before release

 * Does Travis CI pass?
 * Think about any documentation changes that are needed
 * Verify that `CHANGELOG` is updated (it should have been updated continually)
 * Update `neo4j`’s dependency on `neo4j-core` (if applicable)

## Release

`rake release`

## After release

 * Update version in https://github.com/neo4jrb/neo4j/blob/gh-pages/neo4j.rb (this is the file which allows people to create a new Neo4j Rails app)
 * Check/fix https://github.com/neo4j-examples/movies-ruby-neo4jrb
 * Check/fix https://github.com/neo4j-examples/movies-ruby-neo4j-core
 * Check/fix http://neo4j.com/developer/ruby-course/
 * Check/fix https://neo4j.com/developer/
 * Update current branch version on http://neo4jrb.readthedocs.io/
