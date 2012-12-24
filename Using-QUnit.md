This is currently an experimental feature.

To get setup for QUnit you'll need to configure your suites.  You should make a `test/javascripts` path, and then change your suite(s) to use QUnit.

config/initializers/teabag.rb
```ruby
Teabag.setup do |config|

  config.suite do |suite|
    suite.matcher = "test/javascripts/**/*_test.{js,js.coffee,coffee}"
    suite.javascripts = ["teabag/qunit"]
    suite.helper = "test_helper"
  end

end
```

Since QUnit tests aren't considered specs, we need to adjust the path to point to `test/javascripts`.  At the same time our default file matchers are all looking for `*_spec` files, which isn't accurate as well, so we've changed that to match `*_test` files.

You'll have to do this for all the suites you create where you want to use QUnit.

## Example Test
```javascript
//= require jquery
module("My great feature");

test("will change the world", 2, function() {
  ok(true, "Passing is true");
  ok(typeof(jQuery) !== "undefined");
});
```