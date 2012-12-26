Teabag makes it pretty easy to use Mocha for your tests, and includes some nice support libraries that you might find handy.

To get setup for Mocha just configure your suites to use Mocha instead of Jasmine.  Here's an example of changing the default suite to use Mocha.

config/initializers/teabag.rb
```ruby
Teabag.setup do |config|

  config.suite do |suite|
    suite.javascripts = ["teabag/mocha", "support/expect", "support/sinon"]
  end

end
```

You'll notice that we also included [expect.js](https://github.com/LearnBoost/expect.js) and [sinon.js](http://sinonjs.org) in here -- these are useful libraries that we like, but you're free to use others (like [should.js](https://github.com/visionmedia/should.js/)).  It's also worth noting that you could alternatively require `expect.js` and `sinon.js` from within your spec_helper -- which is advised, but to simplify this article we did it in one step.

You'll have to do this for all the suites you create where you want to use Mocha.

## Example Spec
```javascript
//= require jquery
describe("My great feature", function() {

  it("will change the world", function() {
    expect(true).to.be(true);
    expect(jQuery).to.not.be(undefined);
  });

});
```