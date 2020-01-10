Today I would like to discuss using grid in CSS. We are all familiar with using floats and flex to get CSS to position out information on the page. As mentioned by the instructor, we have a third options available to us now. Grid, works just like it sounds, you can layout your page using a grid to position items. This will provide you better control as well as a visual aid to get your holy grail layout. Thankfully, grid is responsive, which is perfect for mobile first setup. So, like flex, grid is very useful and both can be used to accomplish the same thing. with one-another, this will only allow you greater control over your site. 
You can use them with on another, but to avoid confusion you may want to stay on one or the other. Below we can see them being used to accomplish the same thing. The following code was used from https://tutorialzine.com/2017/03/css-grid-vs-flexbox. 

GRID:

@media (max-width: 600px) {
    .container {
    /*  Realign the grid areas for a mobile layout. */
        grid-template-areas: 
            "header header"
            "main main"
            "sidebar sidebar"
            "footer footer";
    }
}


FLEXBOX:

@media (max-width: 600px) {
    .main-and-sidebar-wrapper {
        flex-direction: column;
    }

    .main {
        margin-right: 0;
        margin-bottom: 60px;
    }
}
