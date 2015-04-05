Goal: Implement a verifySession operation to ensure that the appkey can access the Last.fm service

In order to verify the key, the module request the top track (limit is 1).

```
var session = librarian.createSession(appkey);
session.chart.getTopTracks( { page : 0, limit: 1 }, function (err, chart) {
  if (err) { console.log(err); throw err; }
  console.log(chart);
});
```

When called with a valid api key and secret, it results in a track object and some stats on the request in @attr

```
{ track: 
   { name: 'King Kunta',
     duration: '195',
     playcount: '120871',
     listeners: '48498',
     mbid: '2d584d3c-d6ce-40ec-b23a-7b29c687ac07',
     url: 'http://www.last.fm/music/Kendrick+Lamar/_/King+Kunta',
     streamable: { '#text': '0', fulltrack: '0' },
     artist: 
      { name: 'Kendrick Lamar',
        mbid: '381086ea-f511-4aba-bdf9-71c753dc5077',
        url: 'http://www.last.fm/music/Kendrick+Lamar' },
     image: [ [Object], [Object], [Object], [Object] ] },
  '@attr': { page: '0', perPage: '1', totalPages: '1000', total: '1000' } }
```

When api key or secret is wrong, it results in the message below and the program exits. The information is in the err object.

```
{ error: 10,
  message: 'Invalid API key - You must be granted a valid key by last.fm',
  links: [] }
```

The Last.fm API documentation list error codes for all services, for instance [chart.getTopTracks]((http://www.lastfm.fr/api/show/chart.getTopTracks)

Two test can be added, to evaluate verifySession with a valid key and a wrong key.

```
  describe("VerifySession", function () {

    it("should succeed", function () {
      var appkey = {
        'api_key' : '57e2d341a8664296206b920a55be84c5', //'MY_API_KEY', // REPLACE WITH YOUR OWN
        'secret' : 'b23c2d43c9844c9d23763b8e4428b41b' //'MY_API_SECRET' // REPLACE WITH YOUR OWN
      }
      var session = librarian.createSession(appkey);
      expect( session.api.api_key ).toBe(appkey.api_key);
      
      var status = librarian.verifySession();
      expect( status ).toBe( true );
    });
    
    it("should fail", function () {
      var appkey = { 
        'api_key' : 'WRONG_API_KEY', 
        'secret' : 'WRONG_API_SECRET' 
      }
      var session = librarian.createSession(appkey);
      expect( session.api.api_key ).toBe(appkey.api_key);
      
      var status = librarian.verifySession();
      expect( status ).toBe( false );
    });

  });
```

Add the implementation 

```
function verifySession() {
  var status = false;
  
  if (session != null) {
    session.chart.getTopTracks( { page : 0, limit: 1 }, function (err, chart) {
      if (err) { console.log(err); }
      status = true;
    });
  }
  return status;
}

module.exports = {
  ...
  createSession : createSession,
  verifySession : verifySession
};
```

We face a new problem. The verify always fail when the key is valid. The reason is that the Last.fm request is called asynchronously. The test receives verifySession's response before Last.fm replies and the callback function is called. The failure is not detected either. One of the evidence is that the error message is not shown.  


