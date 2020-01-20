EJS		
Examples from https://ejs.co/
EJS is templating language which will let you generate HTML with JavaScript. To install EJS with NPM use $ npm install ejs
To use ejs input :
let ejs = require('ejs'),
    people = ['geddy', 'neil', 'alex'],
    html = ejs.render('<%= people.join(", "); %>', {people: people});
and your ready to go, you have HTML running in JS. You can garner browser support by downloading a browser build, here is what that syntax would look like:
<script src="ejs.js"></script>
<script>
  let people = ['geddy', 'neil', 'alex'],
      html = ejs.render('<%= people.join(", "); %>', {people: people});
</script>

Here is what the HTML will look like <% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
Then on the JS side you could use this :
let template = ejs.compile(str, options);
template(data);
// => Rendered HTML string

ejs.render(str, data, options);
// => Rendered HTML string

ejs.renderFile(filename, data, options, function(err, str){
    // str => Rendered HTML string
});

Here is also a list of options that you can use in conjunction with the above code; cache, filename, context, compileDebug, client, _with, localsName, rmWhitespace, escape, outputFunctionName, asynce. 
