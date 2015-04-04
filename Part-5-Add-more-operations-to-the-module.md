Goal: Understand modules

Will need more than one function.

In the spec, describe can be nested. The outermost describe represents the module specification. It contains a describe for each function. 

```
describe("Librarian", function () {
  
  var librarian = require('../index.js');
 
  describe("Echo", function () {

    it("should show a when parameter is a", function () {
      expect( librarian.echo('a') ).toBe('a');
    });
    
  });
 
  describe("Twice", function () {

    it("should show aa when parameter is a", function () {
      expect( librarian.twice('a') ).toBe('aa');
    });
    
  });
});
```

There are many ways to declare multiple functions in the module.

You may add many functions to the module.exports object like below.

```
module.exports.twice = function (s) {
  return s + s;
};

module.exports.echo = function (s) {
  return s;
};
```
Run the test to check whether it still works.

```
Finished in 0.01 seconds
4 tests, 4 assertions, 0 failures, 0 skipped
```

Another option is to provide the functions as a map.

```
module.exports = {
  twice : function (s) {
    return s + s;
  },
  echo : function (s) {
    return s;
  } 
};
```

Finally you may want to insulate the function definition from the export and group exports in a map in a more compact way.

```
function echo(s) {
    return s;
};

function twice(s) {
    return s + s;
};

module.exports = {
  twice : twice,
  echo : echo
};
```

There should be 3 tests. Try it out !

```
Finished in 0.007 seconds
3 tests, 3 assertions, 0 failures, 0 skipped
```