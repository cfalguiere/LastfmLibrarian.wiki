Welcome to the LastfmLibrarian wiki!

Playing with Last.FM Node API
================

Follow the instructions at 
https://github.com/maxkueng/node-lastfmapi

This a sample program based on the sample which prints out a track and mimic a scrobble. Scrobble requires the user to be authenticated.

```javascript
// Set up the session
var LastfmAPI = require('lastfmapi');
var lfm = new LastfmAPI({
    'api_key' : 'MY_API_KEY', // REPLACE WITH YOUR OWN
    'secret' : 'MY_API_SECRET' // REPLACE WITH YOUR OWN
});

// Prints out a track
lfm.track.getInfo(
    {
    'artist' : 'Portishead',
    'track' : 'Wandering Star'
    }, 
    function (err, track) {
      if (err) { throw err; }
      console.log(track);
    });

// Authenticate to Last.fm
// Download and run authenticate.js from lastfmapi's samples
// Run node authenticate.js
// The program will launch simple http server to let you authenticate to Last.fm
// It forwards to a simple HTTP page showing the authorization key
// Copy and paste the key hereafter  
var mySessionCreds = {
    'username' : 'myLastFmUsername', // REPLACE WITH YOUR USER ID
    'key' : 'MY_LASTFM_SESSION_KEY' // REPLACE WITH THE KEY 
};
lfm.setSessionCredentials(mySessionCreds.username, mySessionCreds.key);

// Scrobble a track five minutes ago
lfm.track.scrobble(
  {
    'artist' : 'Portishead',
    'track' : 'Wandering Star',
    'timestamp' : Math.floor((new Date()).getTime() / 1000) - 300
  }, function (err, scrobbles) {
    if (err) { return console.log('We\'re in trouble', err); }
    console.log('We have just scrobbled:', scrobbles);
  });
```
