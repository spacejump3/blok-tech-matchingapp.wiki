# Client-side Component

Explain how your client-side progressive enhancement works. 

## What client-side JavaScript are you using?

I made a form with a submit button. The submit button is disabled using JavaScript until atleast one checkbox is checked.

```js
const button = document.getElementById("submit-button");
const checkboxes = document.querySelectorAll('input[type="checkbox"]');

button.disabled = true;

checkboxes.forEach((checkbox) => {
	checkbox.addEventListener("change", () => {
		if (Array.from(checkboxes).some((checkbox) => checkbox.checked)) {
			button.disabled = false;
		} else {
			button.disabled = true;
		}
	});
});
```
So I declare both the button and all the checkboxes. Then, I loop around every checkbox with ```.forEach```. After that I'm using an eventlistener to listen for a change. This basically means whether an input has been modified or not (checked or unchecked). So then I created an if else statement which basically says: if any one of the checkboxes is checked: ```button.disabled = false```. In any other situation: ```button.disabled = true;```

After that I basically made the button visually gray when the button is disabled. Once something is checked, the button turns green!

https://user-images.githubusercontent.com/112871518/225000084-f27560ff-ded9-42f7-8355-d9a8acd11f47.mp4

## Component in HTML

In HTML I made a form with all the inputs and the next and previous buttons.

```html
<h1>What adventuring activities best fit you?</h1>
<form action="adventuringlist" method="POST">
	<h2 class="form-heading">Choose at least one option</h2>
	<div>
		<input type="checkbox" name="category" value="questing" id="questing" />
		<label for="questing">Questing</label>
	</div>
	<div>
		<input type="checkbox" name="category" value="skilling" id="skilling" />
		<label for="skilling">Skilling</label>
	</div>
	<div>
		<input type="checkbox" name="category" value="bank" id="bank" />
		<label for="bank">Bankstanding</label>
	</div>
	<div>
		<input type="checkbox" name="category" value="farming" id="farming" />
		<label for="farming">Farming</label>
	</div>
	<div>
		<input type="checkbox" name="category" value="minigames" id="minigames" />
		<label for="minigames">Minigames</label>
	</div>
	<div class="two-buttons">
		<a href="home" class="btn btn-previous">Previous</a>
		<button class="btn btn-next" id="submit-button" type="submit">See results</button>
	</div>
</form>
```
Seeing this many div's may be an eyesore to some, which I understand. But there's a good reason for why I do this. Basically, every input and label have to be seperated in order for them to be displayed from top to bottom instead of next to each other. Besides that, I also use the div's to add a slight bit of styling (it gets a bit darker when hovering over an option). 

Notice I don't disable the button here in HTML. If I did that, when Javascript is disabled there's no way to go to the next page. This is why I disable it in Javascript instead, so that the default state is that the button is enabled.

## Styling
```css
/* interests list */
button {
	border: none;
}

form {
	margin: auto;
	padding: 1em;
	text-align: left;
	max-width: 20em;
	background-color: #0002;
}

.form-heading {
	margin: 0 0 0.3em 0;
}

.two-buttons {
	display: flex;
	justify-content: space-between;
	flex-wrap: wrap;
	margin-top: 1em;
}

label {
	font-family: "rsPlain", "Times New Roman";
	color: var(--main-text-color);
	width: 100%;
	padding: .3em;
}

label:hover {
	color: #ffffff;
	cursor: pointer;
}

form div:not(:last-of-type):hover {
	background-color: #0002;
}

form div:not(:last-of-type) {
	display: flex;
}

.btn {
	font-size: 1.5em;
	outline: #000000 solid 0.1em;
	outline-offset: -0.1em;
	padding: 0.5em;
	color: #ffffff;
	font-family: "rsPlain", "Times New Roman";
	text-shadow: 0.05em 0.05em 0 #000;

	transition: 0.2s;
}

.btn:hover {
	cursor: pointer;
	box-shadow: 0 0.1em 0 #000;
	transform: translateY(-0.1em);
}

.btn-next {
	background-color: #008000;
}

.btn-next:disabled {
	background-color: #757575;
}

.btn-next:enabled:hover {
	background-color: #00b600;
}

.btn-previous {
	background-color: #a70000;
}

.btn-previous:hover {
	background-color: #ff0000;
}
```
I made sure the UX is very nice using CSS. First of all making sure that there's clear feedback from when you can click on something using hover states. I also made the colors for the next and previous buttons really clear. Lastly I made a very satisfying animation when hovering over the buttons. The button rises up and the color changes to a lighter shade. 

## What is the fallback when JavaScript is not being used?
The fallback is basically the ```button.disabled = true;```. 
```js
const button = document.getElementById("submit-button");
const checkboxes = document.querySelectorAll('input[type="checkbox"]');

button.disabled = true;

checkboxes.forEach((checkbox) => {
	checkbox.addEventListener("change", () => {
		if (Array.from(checkboxes).some((checkbox) => checkbox.checked)) {
			button.disabled = false;
		} else {
			button.disabled = true;
		}
	});
});
```

Whenever JavaScript is not enabled, this line doesn't execute which in turns makes it so the button is enabled by default. So you can still select options in the form and get your results on the next page. This does have the side effect of being able to go to the next page without having selected anything. So you'll get an empty results page. 