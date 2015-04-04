Goal: Create a node module with the lastfmapi sample code as an operation

npm init 
var PI = Math.PI;

module.exports.circumference = function (r) {
  return 2 * PI * r;
};

Exemple de code utilisant le module

var formula = require('./formula.js');
console.log( "Circle circumference: " + formula.circumference(10));