h3. Install Rails for JRuby
<pre>
gem install rails
gem install neo4j --pre
</pre>

h3. Replace ActiveRecord with Neo4j
Edit the config/application.rb
uncomment the line require 'rails/all' and add
<pre>
require "action_controller/railtie"
require "action_mailer/railtie"
require "active_resource/railtie"
require "rails/test_unit/railtie"
</pre>

h3. Include dependency to neo4j
Add the following line to your Gemfile
<pre>
gem 'neo4j', '1.0.0.beta.1'
</pre>

h3. Create app
<pre>
rails new neo4j-rails-example -m http://jruby.org/rails3.rb
cd neo4j-rails-example
rails generate scaffold actor -o=neo4j
</pre>