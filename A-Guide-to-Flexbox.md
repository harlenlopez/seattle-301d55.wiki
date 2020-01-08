I am pretty excited about this topic, I really enjoy the functionality of flexbox, I used them to get the layout on the 201 project and it made life a lot easier. I would like to look a little closer into what they are and how they can be implemented. The name implies what they are perfectly, a flexible box. These allow you to contain either rows or columns inside them. You can also have flex boxes inside of other flex boxes. As you can image, this allows you the opportunity to be very specific on where everything is placed inside the container. Additionally, these work well with with mobile first design, they will stack in the order they are laid out in your CSS. 

Below you find a snippet of the flex containers that I used, there is one large container holding two flex boxes that are in turn holding two additional containers. You can run your containers in either column or row layout to meet your needs. The order you want your content to display will need to match the order in which you input it. Once you have your container setup, your free to move it around the page to the desired location while the rows or columns inside it stay put. hope this helped a little bit to understand these.
HTML
<div class="innerContainer">
    <div class="flex-container3">
      <!-- <p id="vs1">Player One: </p> -->
      <div>
        <img src="img/minus.png" class="counterButton3" id="tier1p1minus" width="70px" height="70 " alt="minus">
      </div>
CSS
 .flex-container {
	  display: flex;
		justify-content:space-between ;
		padding: 0px 12px 0px 12px;
		width: 540px;
  	height: 400px;
		box-shadow: 0 0 8px 8px white inset;
 } 

 .flex-container1 {
	  background: url('../img/fantasyBackground.jpg') no-repeat center/cover;
 }

/* link for image https://images.search.yahoo.com/search/images;_ylt=Awr4zV..jQteVD0AcUhXNyoA;_ylu=X3oDMTE0cmxkb3ZrBGNvbG8DZ3ExBHBvcwMxBHZ0aWQDQTA2MjBfMQRzZWMDcGl2cw--?p=fantasy+background&fr2=piv-web&fr=mcafee#id=98&iurl=https%3A%2F%2Fwallpapercave.com%2Fwp%2FaD9ULLI.jpg&action=click */
.flex-container2 {
	display: flex; 
	justify-content: space-between; 
	padding: 0px 12px 0px 12px;
	background: url('../img/playerBackground.jpg') no-repeat center/cover;
	width: 540px; 
  height: 400px; 
	box-shadow: 0 0 8px 8px white inset; 
}

.container{
	display: flex;
	flex-direction: column;
}

.innerContainer{
	display: flex;
	justify-content: space-evenly;

}