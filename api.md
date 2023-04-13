# API's

Write about what client or third party you researched and why you used specific API's for your feature.

## What web API's did you find that could be implemented in your project?
The fetch API was the one I had to use, since I would mostly make use of a third party API. For that one, I chose a RuneScape clanRanking API. The clanRanking API basically searches for the top 3 highest ranked clans in the game, and you can display that. It's a simple API, but one I can work with and implement in my website.

I originally wanted to use the player_count API, since that one seemed to be more logical for my website. The player_count API returns the current playercount of the game. Sadly, the URL that you need to use doesn't really do a whole lot it seems. I couldn't get it to work and there is basically zero documentation. So in the end I couldn't make use of this API.

Another third party API I found was "Wise Old Man REST API". This is an API where you can enter your own RuneScape username and see your check your progress and which stats are closest to maxing out. I really like this API for a 404 screen or something, because it's a nice extra thing to have. It did seem very difficult to add though. Would've loved to add this one, but for now it might be a bit too advanced.

## Clanranking API
The clanRanking API basically gives you an object with the current 3 highest ranking clans in RuneScape. There are four variables which can be pulled which are: ```rank```, ```clan_name```, ```clan_mates```, and ```xp_total```.

```js
app.get("/*", (req, res) => {
	fetch("https://secure.runescape.com/m=clan-hiscores/clanRanking.json")
		.then((res) => res.json())
		.then((data) => {
			res.render("404", { title: "404", data: data });
		})
		.catch((err) => {
			res.render("404", { title: "404" });
		});
});
```
This is the code in my index.js. Here I use the fetch API to retrieve the clanRanking data. If there are no errors, the 404 will render with the API included. If there is an error, the regular 404 page will just render normally, without the API.

```html
<main>
	<h1>uh oh, seems like this page does not exist :(</h1>
	<h2 class="small-heading">In the meantime, these are the top 3 clans in RuneSape:</h2>
	<% if(data){ %>
		<ul class="api-ul">
			<% for(var i=0; i < data.length; i++) {%>
			<li><%= data[i].rank %></li>
			<li><%= data[i].clan_name %></li>
			<% } %>
		</ul>
		<% } else{ %> <% } %>
	<a href="../home">Please return home</a>
</main>
```
In the EJS file I grab the variables I want to display, in this case 'rank' and 'clan name'. So if the data is available, the ```ul``` will be displayed with those two variables. I use a ```ul``` and a ```li``` so that it's semantically correct and style it easier. If the data is not available, the ```ul``` will not be displayed.

![image](https://user-images.githubusercontent.com/112871518/231860207-7a284e43-81cf-4e3c-b720-0514acd6d747.png)

```css
/* 404 */
.api-ul {
	font-family: "rsPlain", "Times New Roman";
	color: #ffffff;
	display: flex;
	flex-wrap: wrap;
	max-width: 20em;
	margin: auto;
}

.api-ul li {
	outline: none;
	box-shadow: none;
	padding: 1em;
	flex: 33%;
	margin: 0;
}

.api-ul li:nth-child(1) {
	color: #00ff15;
}

.api-ul li:nth-child(3) {
	color: #cfcfcf;
}

.api-ul li:nth-child(5) {
	color: #a38366;
}

.small-heading {
	font-size: 1.2em;
}
```

With a little bit of styling, I made it look like this. So whenever the top 3 is changed, this list will update based on the current ranking of the clans!