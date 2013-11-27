You can use Teaspoon to test AngularJS.

## Unit Testing

You don't need anything particular for unit testing. Just follow the teaspoon documentation for either Jasmine or Mocha; both are fully supported by the AngularJS team. The only requirement is that you must include [angular-mocks.js](http://docs.angularjs.org/api/ngMock). You may download the file into `test/javascripts/support` then load it in `test/javascripts/spec_helper.js`:

```javascript
//= require "application"
//= require "support/angular-mocks"
```

And you're set. Head over to the [AngularJS guide on unit testing](http://docs.angularjs.org/guide/dev_guide.unit-testing) for learning how to unit-test your application.

### Fixtures

You may use teaspoon's fixtures, and use them with $httpBackend for instance:

```javascript
angular.module('myapp', []).controller('DocumentListCtrl', function ($http, $scope) {
  $http.get('/documents').success(function (documents) {
    scope.documents = documents;
  });
});
```

```javascript
fixture.preload("documents.json");

describe("Using fixtures", function () {
  var $http, fixtures, scope;

  beforeEach(module('myapp'));
  beforeEach(inject(function ($injector, $controller, $rootScope) {
    fixtures = fixture.load("documents.json");

    $http = $injector.get('$httpBackend');
    $http.expectGET('/documents').respond(200, fixtures[0]);

    scope = $rootScope.$new();
    $controller('DocumentListCtrl', { $scope: scope });
    $http.flush();
  });

  it("must fetch documents", function () {
    expect(scope.documents.length).toEqual(fixtures[0].length);
  });
});
```

## E2E testing

For **E2E testing** (or integration testing), teaspoon provides an experimental integration of angular-scenario's runner.