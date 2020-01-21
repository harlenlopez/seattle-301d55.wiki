Ejs partials
This will be handy when you are going to use the same HTML on multiple views. To do this, we will need to create patials. In this example from https://medium.com/@henslejoseph/ejs-partials-f6f102cb7433 you can see that they put did this in in the views and partials directory file.
   <div class="header clearfix">
        <nav>
            <ul class="nav nav-pills pull-right">
                <li role="presentation"><a href="/">Home</a></li>
            </ul>
            <h3 class="text-muted">Node.js Blog</h3>
        </nav>
    </div>
You will need to also have a file called footer.ejs in the same directory like this from the same site:
<footer class="footer">
        <p>© 90210 Lawyer Stuff.</p>
    </footer>
Once these are created, use them in the home.ejs as well as the post.ejs. as well seen in the class demo today, the “wonky Duck” <% %> is used to open and close the EJS. This allows to output content onto the page. As you can see from this example from the webpage they are used to output the unescaped content.
<body>
        <div class="container">
            <%- include('partials/navbar') %>
            <div class="jumbotron">
                <h1>All about Node</h1>
                <p class="lead">Check out our articles below!</p>
            </div>
            <div class="row">
                <div class="col-lg-12">
                    <div class="list-group">
                      <!-- loop over blog posts and render them -->
                      LIST_OF_POSTS
                    </div>
                </div>
            </div>
            <%- include('partials/footer') %>
        </div>
    </body>

