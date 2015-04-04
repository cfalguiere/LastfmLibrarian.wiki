Goal: run a test again the functions of the module 

Write a new spec file describing twice features. The test code requires the module. The main file of the module can be found in the parent directory

```
describe("Twice", function () {
  var librarian = require('../index.js');
  
  it("should show aa when parameter is a", function () {
    expect( librarian.twice('a') ).toBe('aa');
  });
});
```

Try it out !

```
Finished in 0.006 seconds
2 tests, 2 assertions, 0 failures, 0 skipped
```

