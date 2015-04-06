Goal: For each top track I want to read the number of plays done by a user in order to detect tracks I did not play yet. This information is provided by the getTrackInfo API.

For this step I will have to call an authenticated service. If you went through the Part 1 example you already have a session key which is valid for a period of time. Otherwise, you will have to run the authenticate.js program to authenticate to Last.fm.

```
function registerUser(userCredentials) {
  session.setSessionCredentials(userCredentials.username, userCredentials.key);
  username = userCredentials.username;
}

function registeredUser() {
  return username;
}
```
And the function's unit test

``` 
  describe("registerUser", function () {

    it("should set the username", function () {
      var userCredentials = {
          'username' : 'someone',
          'key' : 'akey'
      };

      librarian.registerUser(userCredentials);
      expect( librarian.registeredUser() ).toBe('someone');
    });

  });
```

Now let's call the getTrackInfo request. The same pattern can be applyed. As I want the playcount for the user I pass the username.

In index.js
```
function findUserTrackInfo(artistName, trackName) {
  return new Promise(function(resolve, reject) {
        session.track.getInfo(
          { artist : artistName, track : trackName, autocorrect: 1,
            username : username
          }, function (err, trackInfo ) {
                if (err) { reject(err); }
                resolve( trackInfo );
              });
    });
 }
```

And in example.js
```
  librarian.findUserTrackInfo(artistName, trackName).then( function (trackInfo) {
      console.log(trackInfo);
  }).catch(function(e) {
    console.log("Exception while processing artist " + artistName + " track " + trackName );
    console.log(e);
  });
```

And it results in a JSON file as below.

```
{ id: '5317',
  name: 'Mysterons',
  mbid: '6f3373ab-76a1-4a22-9a7f-eef1ec664baf',
  url: 'http://www.last.fm/music/Portishead/_/Mysterons',
  duration: '306000',
  streamable: { '#text': '0', fulltrack: '0' },
  listeners: '600006',
  playcount: '3216382',
  userplaycount: '10',
  userloved: '1',
  artist: 
   { name: 'Portishead',
     mbid: '17e0ef75-fae9-4fa3-b6f6-39a8c986d686',
     url: 'http://www.last.fm/music/Portishead' },
  album: 
   { artist: 'Portishead',
     title: 'Dummy',
     mbid: '8f468f36-8c7e-4fc1-9166-50664d267127',
     url: 'http://www.last.fm/music/Portishead/Dummy',
     image: [ [Object], [Object], [Object], [Object] ],
     '@attr': { position: '1' } },
  toptags: { tag: [ [Object], [Object], [Object], [Object], [Object] ] } }
```

The attribute I am looking for is userplaycount.

Let's write a unit test to ensure that the results is the correct track and holds the userplaycount.

```
  describe("findUserTrackInfo", function () {

    it("should return Mysterons and more than 10 plays", function () {

      expect( session ).not.toBeNull();

      var artistName = "Portishead";
      var trackName = "Mysterons";

      var trackInfo = null;
      var done = false;
      librarian.findUserTrackInfo(artistName, trackName).then( function (res){
        trackInfo = res;
        done = true;
      }).catch(function(e) {
        console.log("Exception when calling findUserTrackInfo");
        console.log(e);
        done = true;
      });

      waitsFor(function() {
        return done;
      }, "Timed out", 10000);

      runs(function() {
        expect( trackInfo ).not.toBeNull();
        expect( trackInfo.name ).toBeDefined();
        expect( trackInfo.userplaycount ).toBeDefined();
        expect( trackInfo.name ).toBe( trackName );
        expect( trackInfo.userplaycount ).toBeGreaterThan( 9 );
      });

    });

  });
```

Volia, another test passed.

```
Finished in 7.236 seconds
1 test, 15 assertions, 0 failures, 0 skipped
```

