Goal: Turn the Part 1 code into a module. First step is to implement a createSession operation to store and share the LastfmAPI session.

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

Let's start with a the first step of the program we made in Part 1, the session acquisition.

```
var LastfmAPI = require('lastfmapi');

var lfm = new LastfmAPI({
    'api_key' : 'MY_API_KEY', // REPLACE WITH YOUR OWN
    'secret' : 'MY_API_SECRET' // REPLACE WITH YOUR OWN
});
```

In index.js, it is converted into a getSession operation.

```
function createSession() {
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
  createSession : createSession
};
```

Let's write a sample program using the module 

```
var librarian = require('./index.js');

var appkey = {
  'api_key' : 'MY_API_KEY', // REPLACE WITH YOUR OWN
  'secret' : 'MY_API_SECRET' // REPLACE WITH YOUR OWN
}
var session = librarian.createSession(appkey);
console.log( session );
```

It results in the trace below. 

```
{ api: 
   { url: '/2.0',
     host: 'ws.audioscrobbler.com',
     format: 'json',
     secret: 'MY_API_SECRET',
     api_key: 'MY_API_KEY',
     useragent: 'lastfm-node' },
  sessionCredentials: null,
  album: { lastfm: [Circular] },
  artist: { lastfm: [Circular] },
  auth: { lastfm: [Circular] },
  ...
  venue: { lastfm: [Circular] } }


Create a new spec file and add the test. The test depends on the module. The session initialization returns a JSON document containing the keys, urls and some basic informations. Let's test the format to ensure that the connection is established.

```
describe("Librarian", function () {

  var librarian = require('../index.js');

  describe("CreateSession", function () {
    it("should show the session apikey", function () {
      expect( librarian.createSession().api.api_key ).toBe('json');
    });    
  });
});
```

I would like to remove the API key and secret from the module code. These credentials will be passed as parameters instead. The spec is now as below

```
    it("should show the session apikey", function () {
      var appkey = {
        'api_key' : 'MY_API_KEY', // REPLACE WITH YOUR OWN
        'secret' : 'MY_API_SECRET' // REPLACE WITH YOUR OWN
      }
      var session = librarian.createSession(appkey);
      expect( session.api.api_key ).toBe(appkey.api_key);
    });
```

And service code becomes 

```
var session = null;
function createSession(appkey) {
  // Set up the session
  var lfm = new LastfmAPI(appkey);
  session = lfm;
  return lfm;
}
```

It you try to test with wrong app key and secret, you will notice that this service basically creates a context object. It does not place any request and cannot verify the key. It may fail on first request is the key is wrong.

The goal of this test is not to verify that lastfmapi does the job. The purpose of this test is to check whether the context object we share is consistent with the information we passed to the service.

In order to verify the session credential, a verifySession operation will be added. This operation will request the top artist in the chart. Should the key be wrong, this request will fail. 

