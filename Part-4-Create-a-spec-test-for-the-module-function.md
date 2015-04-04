Goal: run a test again the functions of the module 

Write a new spec describing what twice should do. The test code requires the module.

```
describe("Twice", function () {
  var librarian = require('../index.js');
  
  it("should show aa when parameter is a", function () {
    expect( librarian.twice('a') ).toBe('aa');
  });
});
```