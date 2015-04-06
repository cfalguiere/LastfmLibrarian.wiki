Goal : call getTrackInfo for each track of the top 10 of an artist and keep only the track that I never played.

The major problem we have to solve here is to loop over the top ten. The first request will return a promise, and then will spawn a request for each track of the top ten. So How can we be called when everything is completed ?

But how does the promise chaining work ? Let's start with a very simple process. The first promise returns a letter as a promise. The .then is passed the onFulfillment function and this function will return another letter. As it is a Value, .then will turn it into a promise that is fulfilled immediatement. The chaining expects each element to return a promise.

```
  var pr1 = new Promise( function(resolve, reject) {
     resolve( "A" );
  });    
                        
  pr1
  .then( function (res) { 
    console.log(res);
    return A + "B"
  }).then( function (res) { 
    console.log(res);
  });       
```

It is similar to 

```
  pr
  .then( function (res) { 
    console.log(res);
    return   new Promise(function(resolve, reject) {
     resolve( res + "B" );
    })
  }).then( function (res) { 
    console.log(res);
  });                       
```

By the way, the output of this piece of code is 
```
A
AB
```

Great. Now what about adding a letter to an array returned as a promise. This is what we will receive from the top ten function.

```
 var pr2 = new Promise( function(resolve, reject) {
     resolve( [ "A", "B" ] );
  });

  pr2
  .then( function (res) {
    console.log(res);
    var items = [];
    for (i = 0; i < res.length; i++) {
      items.push( res[i] + "Z" );
    }
    return items;
  }).then( function (res) {
    console.log(res);
  });

```

Ok, .then will turn the array into a promise. 
```
[ 'A', 'B' ]
[ 'AZ', 'BZ' ]
``

But what happend if the result is an array of promises ?

```
  pr2
  .then( function (res) {
    console.log(res);
    var items = [];
    for (i = 0; i < res.length; i++) {
      var p =  new Promise(function(resolve, reject) {
         resolve( res[i] + "Z" );
      });
      items.push( p );
    }
    return items;
  }).then( function (res) {
    console.log(res);
  });
```

Promises are not realized when the last then completes. 
``
[ 'A', 'B' ]
[ { then: [Function] }, { then: [Function] } ]
```

Promise.all will turn the array of promises into a promise that will be fulfilled when all the the promises of the array are fulfilled. 

```
  pr2
  .then( function (res) {
    console.log(res);
    var items = [];
    for (i = 0; i < res.length; i++) {
      var p =  new Promise(function(resolve, reject) {
         resolve( res[i] + "Z" );
      });
      items.push( p );
    }
    return Promise.all(items);
  }).then( function (res) {
    console.log(res);
  });
```

Now the program outputs the correct answer.  
```
[ 'A', 'B' ]
[ 'AZ', 'BZ' ]
```

This is the pattern will we use to chain the top ten and the request for each track info.

This piece of code fetch the top ten and get the track info for each. It makes use of the function added in previous part.

```
  librarian.findTopTenOfArtist(artistName).then( function (tracks) {
      var userTrackInfos = [];
      for (i = 0;  i < tracks.track.length; i++) {
        var track = tracks.track[i];
        userTrackInfos.push(
          librarian.findUserTrackInfo(track.artist.name, track.name)
        )
      }
      return Promise.all(userTrackInfos);
  }).then( function (trackInfos) {
      for (i = 0;  i < trackInfos.length; i++) {
        var trackInfo = trackInfos[i];
        console.log( trackInfo.name + " " + trackInfo.userplaycount );
      }
  }).catch(function(e) {
    console.log("Exception while processing artist " + artistName + " track " + trackName );
    console.log(e);
  });;
```

Amazing !

Here is the output 

```
Glory Box 11
Roads 7
Sour Times 10
Mysterons 10
Strangers 7
Numb 5
It Could Be Sweet 7
Wandering Star 5
All Mine 8
The Rip 1
```

We need a little bit of rework.

In index.js
```
function findAllUserTrackInfos(tracks) {
      var userTrackInfos = [];
      for (i = 0;  i < tracks.track.length; i++) {
        var track = tracks.track[i];
        userTrackInfos.push(
          findUserTrackInfo(track.artist.name, track.name)
        )
      }
      return Promise.all(userTrackInfos);
 }
```

Now the function can be passed to .then because it expects a top ten response.

```
librarian.findTopTenOfArtist(artistName).then( 
      librarian.findAllUserTrackInfos
  ).then( function (trackInfos) {
      for (i = 0;  i < trackInfos.length; i++) {
        var trackInfo = trackInfos[i];
        console.log( trackInfo.name + " " + trackInfo.userplaycount );
      }
  }).catch(function(e) {
    console.log("Exception while processing artist " + artistName + " track " + trackName );
    console.log(e);
  });;
```

Here is the unit test.

```
  describe("findAllUserTrackInfos", function () {

    it("should return a  track info for each track of the top ten reponse", function () {

      expect( session ).not.toBeNull();

      var artistName = "Portishead";

      var trackInfos = null;
      var done = false;
      librarian.findTopTenOfArtist(artistName).then( 
          librarian.findAllUserTrackInfos
      ).then( function (res) {
        trackInfos = res;
        done = true;
      }).catch(function(e) {
        console.log("Exception while processing artist " + artistName + " track " + trackName );
        console.log(e);
        done = true;
      });;
      
      waitsFor(function() {
        return done;
      }, "Timed out", 10000);

      runs(function() {
        expect( trackInfos ).not.toBeNull();
        expect( trackInfos.length ).toBe( 10 );
      });

    });

  });
```

Passing the response as the parameter to findAllUserTrackInfos makes it easier to use. However I would like the function to accept a plain array. Let's transform the function so that it takes either any objet containing a track property or an array of track.

```
function findAllUserTrackInfos(sometracks) {
      var tracks = sometracks;
      if ( sometracks.hasOwnProperty('track') )  { tracks = sometracks.track; } 
      var userTrackInfos = [];
      for (i = 0;  i < tracks.length; i++) {
        var track = tracks[i];
        userTrackInfos.push(
          findUserTrackInfo(track.artist.name, track.name)
        )
      }
      return Promise.all(userTrackInfos);
 }
```

Now the function accepts two types of parameters and can be called with an array like below 

```
      var tracks = [ { name: 'Glory Box', artist: { name: 'Portishead' } },  
                     { name: 'Roads', artist: { name: 'Portishead' } } ];
      
      librarian.findAllUserTrackInfos(tracks).then( function (res) {
        ...
      }).catch(function(e) {
        ...
      });;
```

In order to filter the 0 playcounts, a helper function is created. I have also created a log helper to log the name out of the Track object. As they expect an array of tracks, these function can be more more easily in the .then blocks.

```
  var artistName = "Portishead";

  var filterMoreThan10Plays = function (trackInfos) {
      return trackInfos.filter( function (track) { return track.userplaycount > 10; } );
  }

  var logTrackName = function (tracks) {
      return tracks.map( function (track) { console.log(track.name); } );
  }

  librarian.findTopTenOfArtist(artistName)
  .then( librarian.findAllUserTrackInfos )
  .then( filterMoreThan10Plays )
  .then( logTrackName )
  .catch(function(e) {
    console.log("Exception while processing artist " + artistName );
    console.log(e);
  });;
```

The output of this piece of code is 

```
Glory Box
```

This example actually filters out tracks that I played more than 10 times because none of the top ten tracks had playcount 0. Filtering tracks that had never play would rely on another function like 

```
  var filterNeverPlayed = function (trackInfos) {
      return trackInfos.filter( function (track) { return track.userplaycount < 1; } );
  }
```
