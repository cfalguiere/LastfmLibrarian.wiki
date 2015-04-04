**Goal:**  Setup the NPM environment and create a sample node module 

Create a directory for the node module and move to the node project's directory

```
$ mkdir lastfmlibrarian
$ cd $_
```
Initialize the node project

```
$ npm init 
```

Write the module in index.js

```
module.exports.twice = function (s) {
  return s + s;
};
```

Try to call the module from the node prompt

```
$ node
var librarian = require('./index.js');
console.log( librarian.twice('a') );
```

It should result in "aa"

Use Ctrl-C twice to exit the node shell.