Goal: remove the credentials from the code and store them in separate file 

Let's try to read the configuration file in the sample program. Readfile requires the module 'fs'. Read functions are usually asynchronous in Node. However, there is also a synch readfile. As the file is very small, this is the one I will use.

Here is the configuration file with dummy values. 

```
{
  "api" : { "api_key" : "TODO_ENTER_YOURS_HERE",
            "secret" : "TODO_ENTER_YOURS_HERE" },
  "user" : { "username" : "TODO_ENTER_YOURS_HERE",
             "password_hash" : "TODO_ENTER_YOURS_HERE" }
}
```

The program will replace appkey with the api elements from the configuration file.
```
var fs = require('fs');
...
var appkey = {
  'api_key' : 'MY_API_KEY', // REPLACE WITH YOUR OWN
  'secret' : 'MY_API_SECRET' // REPLACE WITH YOUR OWN
}

var configFileName = 'lastfm_config.json';
var lastfmConfig = JSON.parse(fs.readFileSync(configFileName, 'utf8'));
var session = librarian.createSession(lastfmConfig.api);
```

Here is the complete code. A try/catch block is added to handle the cases where the file is missing and display a debugging message.

```
var fs = require('fs');
...
var configFileName = 'lastfm_config.json';
try {
  var lastfmConfig = JSON.parse(fs.readFileSync(configFileName, 'utf8'));
  var session = librarian.createSession(lastfmConfig.api);
  console.log( session );
  librarian.verifySession().then(function (res){
    console.log(res);
  })
}
catch (e) {
  console.log("Loading Last.fm configuration. Could not read the configuration file " + configFileName);
  console.log(e);
}
```

Now let's change the spec test. The spec test also requires the module fs. The configuration object must be visible from the spec and it is declared in the outermost describe.

BeforeEach will be called before any test in the same scope. It reads the file and check if data meet the criteria. It logs a message and fails whenever the file could not be found.

The spec now gets the appkey from the lastfmConfig object.

```
describe("Librarian", function () {
  ...
  var fs = require('fs');

  var lastfmConfig = null;

  beforeEach(function() {
      if (lastfmConfig != null)
        return;

      var configFileName = 'lastfm_config.json';
      try {

        var tmpConfig = JSON.parse(fs.readFileSync(configFileName, 'utf8'));
        expect(tmpConfig).toBeDefined();
        expect(tmpConfig.api).toBeDefined();
        expect(tmpConfig.api.api_key).toBeDefined();
        expect(tmpConfig.api.api_key.length).toBeGreaterThan(10);
        expect(tmpConfig.api.secret).toBeDefined();
        expect(tmpConfig.api.secret.length).toBeGreaterThan(10);

        lastfmConfig = tmpConfig;

      }
      catch (e) {
        console.log("Could not load last.fm configuration file");
        console.log(e);
        expect(lastfmConfig).not.toBeNull();
      }

  });

  describe("VerifySession", function () {

    it("should succeed", function () {
      
      expect( lastfmConfig ).not.toBeNull();
      var appkey = lastfmConfig.api;
      
      var session = librarian.createSession(appkey);
      expect( session.api.api_key ).toBe(appkey.api_key);
...
```

