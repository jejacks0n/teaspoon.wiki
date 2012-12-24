By default Teabag uses Jasmine.  You shouldn't have to do anything at all to get your specs running / passing using Jasmine.

Congratulations, you're done.  Now go write some specs.

## Example Spec
```javascript
//= require jquery
describe("My great feature", function() {

  it("will change the world", function() {
    expect(true).toBe(true);
    expect(jQuery).toBeDefined();
  });

});
```