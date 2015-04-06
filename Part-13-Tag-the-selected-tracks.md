Goal: create tags for each unplayed track 

AddTrack function 
```
function addTagsToTrack(artistName, trackName, tagList) {
  return new Promise(function(resolve, reject) {
        session.track.addTags(
          artistName, 
          trackName,
          tagList,
          function (err, track ) {
                if (err) { reject(err); }
                resolve( "tags " + tagList.join(',') + " added to " + artistName + " - " + trackName );
              });
    });
 }
```

Example code
```
var artistName = "Cynic";
var trackName = "Integral";
librarian.addTagsToTrack(artistName, trackName, ["test1"])
  .then( function (res) { console.log(res) } )
  .catch(function(e) {
    console.log("Exception while processing artist " + artistName + " track " + trackName );
    console.log(e);
  });;
```

Now I can write the program that tags all the top ten I never played. 

```
  var filterNeverPlayed = function (trackInfos) {
      return trackInfos.filter( function (track) { return track.userplaycount < 1; } );
  }

  var mapAddTag = function (tracks) {
      console.log("adding tags");
      return Promise.all(
        tracks.map( function (track) {
          librarian.addTagsToTrack(track.artist.name, track.name, ["test2"])
          return track
        })
      );
  }

  var logTrackName = function (tracks) {
      console.log("updated tracks");
      return tracks.map( function (track) { console.log(track.name); } );
  }

  librarian.findTopTenOfArtist(artistName)
  .then( librarian.findAllUserTrackInfos )
  .then( filterNeverPlayed )
  .then( mapAddTag )
  .then( logTrackName )
  .catch(function(e) {
    console.log("Exception while processing artist " + artistName );
    console.log(e);
  });;
```

I feature out that it ignores most of the tracks. The reason is that the tracks I started to play or added a tag have a userplaycount. But tracks I never play or tag does not have the property.

Here is the correct filter 
```
  var filterNeverPlayed = function (trackInfos) {
      return trackInfos.filter( function (track) { 
        return !track.hasOwnProperty('userplaycount')  || track.userplaycount < 1; 
      });
  }
```
