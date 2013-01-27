If you're using RequireJS and want full integration with Teabag you'll want to setup your spec helper something like the following.

spec/javascripts/spec_helper.js

```javascript
//= require require.js
requirejs.config({baseUrl: "/assets"});
Teabag.defer = true;

// Load dependencies (filtering if there are file params), then execute.
require(Teabag.resolveDependenciesFromParams([
  "calculator_spec",
  "songs/bikini_spec"
]), Teabag.execute);
```

The same logic should apply to any AMD library, and doing this allows you to focus run specific files, and provides better integration with the command line interface. If you use this technique it's important to understand that the dependencies should match their file names, otherwise they're loaded twice.

Your specs and implementations should look something like the following:

spec/javascripts/songs/bikini_spec.coffee

```javascript
define("songs/bikini_spec", ["songs/bikini"], function(bikini) {
  describe("bikini", function() {

    it("has the correct size", function() {
      expect(bikini.size).toBe("itsy-bitsy");
    });

  });
});
```

app/assets/javascripts/songs/bikini.js
```javascript
define("songs/bikini", {
  size: "itsy-bitsy",
  color: "polka-dot"
});
```