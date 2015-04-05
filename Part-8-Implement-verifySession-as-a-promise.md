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

{ error: 10,
  message: 'Invalid API key - You must be granted a valid key by last.fm',
  links: [] }
```

It works !
Wait a minute, the error message shows up after the test are completed. Try and change the api keys and you will notice that the test still pass. It ignores the assertions done when the callback returns. 

Jasmine provides waitsFor and runs to test async functions. The test below fails when expected. waitsFor blocks until done is set to true when the callback returns. And runs suspend the control flow until the previous block is completed.

```
    it("should succeed", function () {
      var appkey = {
        'api_key' : 'WRONG_API_KEY', 
        'secret' : 'WRONG_API_SECRET' 
      }
      var session = librarian.createSession(appkey);
      expect( session.api.api_key ).toBe(appkey.api_key);
      expect( session.api.secret ).toBe(appkey.secret);
      
      var done = false;
      var status = true;
      librarian.verifySession().then(function (res){
        status = res;
        done = true;
      })
      
      waitsFor(function() {
        return done;
      }, "Timed out", 5000);

      runs(function() {
        expect( status ).toBe( false );
      });

    });
```

Test for the valid key is similar. Replace wrong secret with your own and change the status initialization to false. 

