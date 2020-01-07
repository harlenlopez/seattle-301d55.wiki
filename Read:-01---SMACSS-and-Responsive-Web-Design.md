

I chose to look at the jQuery specifically. It has been shown that jQuery is on an estimated one quarter of the websites on the web, the reason behind this is that it can make your code simpler. One downside to this is that some older browsers do not support some of selecting methods or will read the white space where others will. jQuery uses CSS selectors instead of forcing you to learn new ways to select elements. Additionally, it also adds additional style selectors. 
These are the basic selectors for jQuery; *, element, #id, .class, selector1, selector2. These select either all elements, elements with the same name, attributes whose value has the same id, elements that have the same value as the class, and elements with more than one selector respectively. Here is some example code from the “Javascript & jQuery interactive front-end web development, by Jon Ducket”
c07/ basic-exampl e.html 
<body>
 <div i d="page" 
<hl id=" header">L ist</hl>
 <h2>Buy groceries</h2>
 <ul> 
<li id="one" class="hot"><em>fresh</em> figs</li> 
<li id="two" class="hot">pine nuts</ li>
 <li id="three" class="hot">honey</li>
 <l i id="four">balsamic vinegar</li> 
< / ul> 
</div> 
<script src="j s/ jquery-1.11. 0 .js "></script> 
<script src="js/basic-example.js"></script>
 </body>

JavaScript example ;
$(' :header').addClass('headline'); 
$(' l i :lt(3) ').hide(). fadeln(l5OO);
$('li').on('click', function() { 
$(this) . remove(); } ) ;
