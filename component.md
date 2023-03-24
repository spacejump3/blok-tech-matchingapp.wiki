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

## What is the fallback when JavaScript is not being used?
The fallback is basically the ```button.disabled = true;```. Whenever JavaScript is not enabled, this line doesn't execute which in turns makes it so the button is enabled by default. So you can still select options in the form and get your results on the next page. This does have the side effect of being able to go to the next page without having selected anything. So you'll get an empty results page. 