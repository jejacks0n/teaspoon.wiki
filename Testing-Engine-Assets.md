It's a common technique to have a dummy application within your engine test suite, and Teaspoon makes it really easy to get setup in that way.

Change the configuration to specify where the root of where your specs live.  You can do this in an initializer in the dummy application, which you can get by running the `rails g teaspoon:install` generator from within the dummy app.

spec/javascripts/teaspoon_env.rb
```ruby
Teaspoon.configure do |config|
  config.root = Your::Engine.root
end
```

After doing that you can create (or move) the spec/javascripts path in the root of your engine.

It's also common that you'd want the rake tasks from the root of your engine as well.  You can add the rake tasks to your own RakeFile by mapping it to run `app:teaspoon`:

```ruby
desc "Run the javascript specs"
task :teaspoon => "app:teaspoon"
```