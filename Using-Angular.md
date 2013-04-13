You can use Teabag to test Angular.  This is an experimental feature and should probably be added to and updated.

To get setup for Angular testing configure your suites to use Angular instead of Jasmine.

config/initializers/teabag.rb
```ruby
Teabag.setup do |config|

  config.suite do |suite|
    suite.javascripts = ["teabag-angular"]
  end

end
```

And in your spec helper:
```javascript
// angular-scenario expectations require futures:
window._expect = function(value) { expect({value: value}) }
```

## Example Spec
```javascript
describe("My great feature", function() {

  it("will change the world", function() {
    _expect(true).toBe(true)
  });

});
```

## Example Fixture Usage
```javascript
fixture.preload("fixture.html", "fixture.json"); // make the actual requests for the files

describe("Using fixtures", function() {
  fixture.set("<h2>Another Title</h2>"); // create some markup manually (will be in a beforeEach)

  beforeEach(function() {
    this.fixtures = fixture.load("fixture.html", "fixture.json", true); // append these fixtures which were already cached
  });

  it("loads fixtures", function() {
    _expect(document.getElementById("fixture_view").tagName).toBe("DIV");
    _expect(this.fixtures[0]).toBe(fixture.el); // the element is available as a return value and through fixture.el
    _expect(this.fixtures[1]).toEqual(fixture.json[0]); // the json for json fixtures is returned, and available in fixture.json
  });
});
```