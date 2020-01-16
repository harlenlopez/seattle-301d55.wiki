Performance and readability for JavaScript. When refactoring to make your JavaScript more readable there is no one rith answer. You want variable to reads like sentences here is an example on refactored code to do that from https://dev.to/healeycodes/refactoring-javascript-for-performance-and-readability-with-examples-1hec
function searchGroups(name) {
  for (let i = 0; i < continents.length; i++) {
    for (let j = 0; j < continents[i].length; j++) {
      for (let k = 0; k < continents[i][j].tags.length; k++) {
        if (continents[i][j].tags[k] === name) {
          return continents[i][j].id;
        }
// Refactor into ->

function searchGroups(name) {
  for (let i = 0; i < continents.length; i++) {
    const group = continents[i]; // This code becomes self-documenting
    for (let j = 0; j < group.length; j++) {
      const tags = group[j].tags;
      for (let k = 0; k < tags.length; k++) {
        if (tags[k] === name) {
          return group[j].id; // The core of this nasty loop is clearer to read
        }
      }
    }
  }
}

Another useful tip is to use return early on after a function like this example from https://dev.to/healeycodes/refactoring-javascript-for-performance-and-readability-with-examples-1hec
function showProfile(user) {
  if (user.authenticated === true) {
    // ..
  }
}// Refactor into ->
function showProfile(user) {
  // People often inline such checks
  if (user.authenticated === false) { return; }// Stay at the function indentation level, plus less brackets
}

Also ensure that you check if there is an API that meets your needs before building out your own. this will save a lot of time on your end.


