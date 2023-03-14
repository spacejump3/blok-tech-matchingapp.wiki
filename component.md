# Client-side Component

Explain how your client-side progressive enhancement works. 

* What client-side JavaScript are you using? Explain your code.

So far it's this":

```js
const button = document.getElementById("submit-button");
const checkboxes = document.querySelectorAll('input[type="checkbox"]');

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
I just made sure the submit button is disabled until atleast one checkbox have been ticked. So I declare both the button and all the checkboxes. Then, I loop around every checkbox with ```.forEach```. After that I'm using an eventlistener to listen for a change. This basically means whether an input has been modified or not (checked or unchecked). So then I created an if else statement which basically says: if any one of the checkboxes is checked: ```button.disabled = false```. In any other situation: ```button.disabled = true;```

After that I basically made the button visually gray when the button is disabled. Once something is checked, the button turns green!

https://user-images.githubusercontent.com/112871518/225000084-f27560ff-ded9-42f7-8355-d9a8acd11f47.mp4

## What is the fallback when JavaScript is not being used?
## How is browser support? Does the feature work in all browsers?