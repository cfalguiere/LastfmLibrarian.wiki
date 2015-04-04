Goal: Turn verifySession response into a promise 

The implementation of verifySession we used in Part 7 does not work. The response is sent before the async function is completed. 

What we would like to do is to return the callback function passed to getTopTracks in order that the caller gets the result of the callback. This is the purpose of promises. The promise returns an object which methods will be called by the caller when the async task is completed. 

The promise module is requested and should be installed with NPM.

```
npm install promise --save
```

Here is the new implementation using promises. 

You must require the promise module. The function creates a Promise and returns it as a result.
resolve act as a deferred return, and reject (not used here) as a referred throw exception. 

```
var Promise = require('promise');

function verifySession() {
  return new Promise(function(resolve, reject) {
    var status = false;

    if (session != null) {
      session.chart.getTopTracks( { page : 0, limit: 1 }, function (err, chart) {
        if (err) { console.log(err); resolve(false); }
        resolve(true);
      });
    } else {
      resolve(false);
    }

  });
}
```

The sample program now expect a promise and realize it with then.

```
var Promise = require('promise');
var appkey = {
  'api_key' : 'WRONG_API_KEY', //'MY_API_KEY', // REPLACE WITH YOUR OWN
  'secret' : 'WRONG_SECRET' //'MY_WRONG_API_KEY' // REPLACE WITH YOUR OWN
}
var session = librarian.createSession(appkey2);
librarian.verifySession().then(function (res){
    console.log(res);
  })
```

This shows false when appkey is wrong, or session has not been created, and true otherwise.

Now let's modify the spec test 

```
  var Promise = require('promise');
...

  describe("VerifySession", function () {

    it("should fail", function () {
      var appkey = { 
        'api_key' : 'WRONG_API_KEY', 
        'secret' : 'WRONG_API_SECRET' 
      }
      var session = librarian.createSession(appkey);
      expect( session.api.api_key ).toBe(appkey.api_key);
      
      librarian.verifySession().then(function (status){
        expect( status ).toBe( false );
      })
    });
...
   // same test with correct key and expects to be true
```

Try it out !

```
Finished in 0.016 seconds
6 tests, 6 assertions, 0 failures, 0 skipped
```

It works !


