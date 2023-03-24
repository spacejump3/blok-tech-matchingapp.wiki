# API's

Write about what client or third party you researched and why you used specific API's for your feature.

## What web API's did you find that could be implemented in your project?
The fetch API was the one I had to use, since I would mostly make use of a third party API. For that one, I chose a RuneScape clanRanking API. I originally wanted to use the player_count API, since that one seemed to be more logical for my website. Sadly, the API is difficult to get working. So instead I used the clanRanking API. It still fits with my website, but it's just a little bit more random.

## How does it work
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
This is the code in my index.js. Here I use the fetch API to retrieve the clanRanking data. If there is an error, the regular 404 page will.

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
In the EJS file I grab the objects I want to display, in this case 'rank' and 'clan name'. 

## Other third party API's
Another third party API I found was "Wise Old Man REST API". This is an API where you can enter your own RuneScape username and see your check your progress and which stats are closest to maxing out. I really like this API for a 404 screen or something, because it's a nice extra thing to have. It did seem very difficult to add though. Would've loved to add this one, but for now it might be a bit too advanced.