Goal: Turn the Part 1 code into a module

Add lastfmapi to the project.
NPM will add lastfmapi to the node-modules directory and into package.json as a runtime dependency.

```
npm install lastfmapi --save
```

You should now have a directory named lastfmapi in node-modules and lastfmapi listed in the package.json as follows 

```
  "dependencies": {
    "lastfmapi": "0.0.6"
  },
```

Let's start with a tre first step of program we made in Part 1.

```
var LastfmAPI = require('lastfmapi');

var lfm = new LastfmAPI({
    'api_key' : 'MY_API_KEY', // REPLACE WITH YOUR OWN
    'secret' : 'MY_API_SECRET' // REPLACE WITH YOUR OWN
});
```

This piece of code creates the Last.fm session.

In index.js, it becomes a getSession function exported as getSession operation.

```
function getSession() {
  var session;
  
  // Set up the session
  var lfm = new LastfmAPI({
      'api_key' : 'MY_API_KEY', // REPLACE WITH YOUR OWN
      'secret' : 'MY_API_SECRET' // REPLACE WITH YOUR OWN
  });
  return lfm;
}

module.exports = {
  twice : twice,
  echo : echo,
  getSession : getSession
};
```

Create a new spec file and  add the test. The test depends on the module. The session initialization returns a JSON document containing the keys, urls and some basic informations.

```
describe("Librarian", function () {

  var librarian = require('../index.js');

  describe("GetSession", function () {
    it("should show the session format", function () {
      expect( librarian.getSession().api.format ).toBe('json');
    });    
  });
});
```

