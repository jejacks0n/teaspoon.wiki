This is currently an experimental feature.

To get setup for QUnit you'll need to configure your suites.  Here's an example of changing the default suite to use QUnit.

config/initializers/teabag.rb
```ruby
Teabag.setup do |config|

  config.suite do |suite|
    suite.matcher = "test/javascripts/**/*_test.{js,js.coffee,coffee}"
    suite.javascripts = ["teabag/qunit"]
  end

end
```

Since QUnit tests aren't considered specs, we need to adjust the path to point to `test/javascripts`.  At the same time our default file matchers are all looking for `*_spec` files, which isn't accurate as well, so we've changed that to match `*_test` files.

You'll have to do this for all the suites you create where you want to use QUnit.