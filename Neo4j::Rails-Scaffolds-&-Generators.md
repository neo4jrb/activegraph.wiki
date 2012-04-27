h4. Rails Neo4j Project Template

Example of creating an Neo4j Application from scratch, type

<pre>
gem install rails
rails new myapp -m http://andreasronge.github.com/rails3.rb
cd myapp
bundle
rails generate scaffold User name:string email:string
rails s
</pre>
open a webbrowser: http://localhost:3000/users


h3. Neo4j.rb Scaffolds

You can use the standard Rails 3 generators to create your models, controllers, routes, tests and views, by passing 'neo4j' as the ORM for generators to use:

<pre>> rails generate scaffold User name:string born:date --orm=neo4j</pre>

You can also set up your application configuration to use neo4j as the default ORM for generating templates.  Simply add the following to your application's Rails configuration.  This example also favours RSpec and specifies that fixtures are not to be created:

<pre>config.generators do |g|
  g.orm             :neo4j
  g.test_framework  :rspec, :fixture => false
end</pre>

Then you can simply call generators as normal without having to specify the ORM:

<pre> rails generate model Admin --parent User</pre>

To undo what was just generated:

<pre> rails destroy model Admin</pre>

To create a model with timestamps:

<pre>rails generate scaffold Post title:string --timestamps</pre>


h3. Installation and Configuration

If you don't want to use the Neo4j Project template above you can do it yourself.

h4. Replace ActiveRecord with Neo4j

Edit the config/application.rb
comment the line require 'rails/all' and add
```ruby
require "action_controller/railtie"
require "action_mailer/railtie"
require "active_resource/railtie"
require "rails/test_unit/railtie"
require "sprockets/railtie" # Rails 3.1+ only
require 'neo4j'
```

h4. Include Dependency to Neo4j

Add the following line to your Gemfile
<code>
gem 'neo4j', '1.0.0'
</code>
and remove all sql gems. Install the gems specified in your Gemfile @bundle install@
