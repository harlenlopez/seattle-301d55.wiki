Scalable and Modular Architecture for CSS or SMACSS for short is a way to organize you CSS files to allow you to find the corresponding sections easier.  This is useful on sites that will have a need to scale in the future. Additionally, if you are not the only one who will be working on the site, thenit will help your team be able to find the correct code more easily. So to start, you will want to create these five types of categories; Base, Layout, Module, State, and Theme. So lets cover what each one of these five are. Base is your defaults, these will be your single element selectors. Layout is pretty straight forward, these are going to be the rules that section out your page. Modules are going to be the design features that are modular. State is the going to tell the modules or layout whether it is going to be hidden or not, they describe how each module will look on defferent size screens and such. The Theme is basically the same as State, however, the book notes this rule usually is not required by most sites.  below is an example of Base styles from the book.


http://smacss.com/book/categorizing
html, body, form { margin: 0; padding: 0; }
input[type=text] { border: 1px solid #999; }
a { color: #039; }
a:hover { color: #03C; }