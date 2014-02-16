**Note:** This page seems out of date, and should be addressed.<br/>
**Note:** This is an experimental feature and should probably be added to and updated.

To get setup for Angular Scenarios just configure your suites to use Angular. Here's an example of changing the default suite to use Angular.

spec/teaspoon_env.rb
```ruby
Teaspoon.configure do |config|
  config.suite do |suite|
    suite.use_framework :angular
  end
end
```

Then define an _expect method in your spec helper:

```javascript
// angular-scenario expectations require futures:
window._expect = function(value) { expect({value: value}) }
```

### Example Spec

```javascript
describe("My great feature", function() {

  it("will change the world", function() {
    _expect(true).toBe(true)
  });

});
```

### Example Fixture Usage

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

### Example Directive Spec

This test expects there to be a directive that restricts to an (E)lement and a scoped property called `aScopeProp`. It also expects that you are using external templates (via the directive object property `templateUrl`), in this case it is expecting a HAML-marked-up template. You'll need to make sure you're loading angular-mocks.js along with angular.js, and likely angular-resource.js.

```javascript
describe('Test My Directive', function() {
  var el, scope, $httpBackend;

  // we have to mock out test version of our application and 
  // decorate $httpBackend for the ngMockE2E version, otherwise 
  // it'll try and use the standard $httpBackend provider from angular mocks.
  var myAppDev = angular.module('myAppDev', ['ngMockE2E']);
  myAppDev.config(function ($provide) {
    $provide.decorator('$httpBackend', angular.mock.e2e.$httpBackendDecorator);
  }); 

  beforeEach(angular.mock.module("myAppDev"));

  beforeEach(inject(function($injector) {
    // grab the $httpBackend provider we decorated above and
    // make sure the HAML template is served by the server and not locally
    $httpBackend = $injector.get('$httpBackend');
    $httpBackend.whenGET('path/to/my/_partial').passThrough();
    // a note about the above line; since your HAML is likely served to the browser via a GET request,
    // we have to get the template via the whenGet() instead of traditionally via the html2js preprocessor    
    // that is found in Karma JSRunner
  }));

  beforeEach(inject(function($compile, $rootScope) {
    // make our scope easier to reference
    scope = $rootScope;
    // create a mock bit of data that matches the same-named scoped property from our directive
    scope.aScopeProp = "foo";

    // mock the rendered markup we expect and compile it and setup the data-binding
    el = angular.element('<myDirective><p>{{aScopeProp}}</p></myDirective>');
    $compile(el)(scope);
    scope.$digest();
  }));

  it('should show current property text', function() {
    // the p element should contain our expected property text
    expect(el.find("p").text()).toContain("foo"); 
  });
});
```