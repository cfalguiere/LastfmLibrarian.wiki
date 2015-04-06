Goal: Now it's time to call the Last.fm service to get some information. Let's read the top 10 of an artist.

Here is the piece of code that does the job with lastfmapi.

```
  var top10 = session.artist.getTopTracks(
    { artist : artistName, autocorrect: 1,
      page: 0, limit: 10
    }, function (err, top) {
      if (err) { console.log(err); throw err; }
        console.log(top);
    });
 ```

It results in a JSON document consisting in 10 tracks and a summary which indicates the total number of tracks and the number of pages

```
{ track: 
   [ { name: 'Glory Box',
       duration: '305',
       playcount: '185383',
       listeners: '63933',
       mbid: '8f88fcfa-b6ba-4c9b-ac41-769bd910da25',
       url: 'http://www.last.fm/music/Portishead/_/Glory+Box',
       streamable: [Object],
       artist: [Object],
       image: [Object],
       '@attr': [Object] },
     ...
     { name: 'Sour Times',
       duration: '254',
       playcount: '109275',
       listeners: '43436',
       mbid: 'a559accb-34da-4ef7-beea-8488911d69a7',
       url: 'http://www.last.fm/music/Portishead/_/Sour+Times',
       streamable: [Object],
       artist: [Object],
       image: [Object],
       '@attr': [Object] } ],
  '@attr': 
   { artist: 'Portishead',
     page: '0',
     perPage: '3',
     totalPages: '334',
     total: '1000' } }
```

As I want to chain some operations, I would like a more compact way of placing the request.

Here is a example of the API I want. It uses promises to chain 3 processes : read the list of top 10, find which one I did listened to yet, and add a tag to the track.

```
  librarian.findTopTenOfArtist(artistName)
    .then( librarian.filterNotPlayed(tracks) )
    .then( librarian.tagToBeListened(tracks) );
```

First thing first let's write the request as a promise.

```
function findTopTenOfArtist(artistName) {
  return new Promise(function(resolve, reject) {
      session.artist.getTopTracks(
        { artist : artistName, autocorrect: 1,
          page: 0, limit: 10
        }, function (err, top) {
            if (err) { reject(err); }  
            resolve(top);
        });
  });
}
module.exports = {
  ...
  findTopTenOfArtist : findTopTenOfArtist
};

```

You may call the function that way 

```
  var artistName = "Portishead";
  librarian.findTopTenOfArtist(artistName).then( function (tracks) {
      console.log(tracks);
  });
```



What's happend if the artist does not exist ? 

Here is the output when the artist does not exist. It's not an error, Last.fm sends a response that consists in a summary and an empty text.

```
{ '#text': '\n    ',
  artist: 'abcdef',
  page: '0',
  perPage: '10',
  totalPages: '0',
  total: '0' }
```

On the other hand, here is the output when something goes wrong. Last.fm sends an error status. a

```
{ error: 10,
  message: 'Invalid API key - You must be granted a valid key by last.fm',
  links: [] }
```

The LastfmAPI module catches this exception and the promise turn into a reject. Here is a way to deal with the exception management. The ending catch will handle the exception and write out the message to the console. In the example below, the second then would have show OK. As an exception occurred, it will not be executed. 

``
  librarian.findTopTenOfArtist(artistName).then( function (tracks) {
      console.log(tracks);
      return "OK";
  }).then( function (res) {
    console.log(res);
  }).catch(function(e) {
    console.log("Exception while processing artist " + artistName );
    console.log(e);
  });
```

You may also want to handle the rejection more specifically. .then accepts two parameters, the function to be called when the promise is fullfilled, and a second parameter which is optional and is the function to be called when the promise is rejected. 

```
  librarian.findTopTenOfArtist(artistName).then( function (tracks) {
      console.log(tracks);
      return "OK";
  }, function(e) {
    console.log("Exception while processing artist " + artistName );
    console.log(e);
  });
```

Now we can write the unit test. This one is similar to VerifySession in Part 8.

```
  describe("findTopTenOfArtist", function () {

    it("should return 10 tracks", function () {

      expect( session ).not.toBeNull();

      var artistName = "Portishead";

      var top = null;
      var done = false;
      librarian.findTopTenOfArtist(artistName).then( function (res){
        top = res;
        done = true;
      }).catch(function(e) {
        console.log("Exception when calling findTopTenOfArtist");
        console.log(e);
        done = true;
      });  

      waitsFor(function() {
        return done;
      }, "Timed out", 10000);

      runs(function() {
        expect( top ).not.toBeNull();
        expect( top.track.length ).toBe(10);
      });

    });

  });
```