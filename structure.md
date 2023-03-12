# Application Structure

Write about how you structured your server and the client / server flow.

## How does the client / server flow work in your application?
There is data in the database (server). In this case it's objects with a name, description, image and a category. When a selection is made it will check which categories you have selected. It will then look in the database for the objects which have the categories which you have selected. This is done using a forEach function. When that is done it will load the next page and only show the objects with the categories that have been selected on the previous page.

```js
// magic list function
app.get("/magic", (req, res) => {
  res.render("magic", { title: "Magic" });
});
```
This code gets the magic.ejs page and renders it.

```js
// magic list function
app.post("/magiclist", async (req, res) => {
  const selection = [req.body.category].flat();
  const collectionMagic = client.db("runescapeNpcs").collection("magic");
  const result = await collectionMagic.find({ category: { $in: selection } }).toArray((err, result) => {
    if (err) throw err;
    return result; 
  });
  res.render("magiclist", {magicNpcList: result, title: "Magic results" });
});
```
This is where the magic happens. I make a post request on /magiclist. const selection will request the categories which have been chosen. These will come in an array since multiple can be chosen. A .flat method here is used to flatten the array if only a single choice is made. Then I make a variable which is collectionMagic, the mongodb collection. The result will be whatever the categories were that were selected, and returning that. Then I use async and await to make sure the data is retrieved before I render the page.

```ejs
        <form action="/magiclist" method="POST">
            <h2 class="form-heading">Choose at least one option</h2>
            <div>
                <input type="checkbox" name="category" value="sara" id="sara">
                <label for="sara">Saradominist magic</label>
            </div>
            <div>
                <input type="checkbox" name="category" value="zammy" id="zammy">
                <label for="zammy">Zamorakian magic</label>
            </div>
            <div>
                <input type="checkbox" name="category" value="guthix" id="guthix">
                <label for="guthix">Guthixian magic</label>
            </div>
            <div>
                <input type="checkbox" name="category" value="runecraft" id="runecraft">
                <label for="runecraft">Runecrafting</label>
            </div>
            <div>
                <input type="checkbox" name="category" value="combat" id="combat">
                <label for="combat">Combat spells</label>
            </div>
            <div class="two-buttons">
                <a href="home" class="btn btn-previous">Previous</a>
                <button href="magiclist" class="btn btn-next" type="submit">See results</button>
            </div>
        </form>
```
This is the form with the checkboxes. As you can see, they all have the name 'category' with each one of them a different value. The form has action="/magiclist" so that when you submit, you will be going to that page. The method is post, so that it is a post request and will send the results of the choices over to the database.
```ejs
    <main>
        <h1>Check out the results!</h1>
        <ul>
            <% magicNpcList.forEach(function(item) { %>
                <li class="results-list">
                    <h2><%= item.name %></h2>
                    <img src="<%= item.img %>" class="card-img">
                    <p><%= item.description %></p>
                </li>
            <% }); %>
        </ul>
        <a href="home" class="return-home-link">return to home</a>
    </main>
```
Then here is the results page. Here, the items will be taken from the database and rendered on this page.

## What data gets send from the client to the server? 
An object with a name, description, image and a category.



## What do you do with the data on the server? (clean / filter etc.)
The data on the server will be filtered depending on which category was chosen. 

## How did you structure your routes (did you mvc)?
I structured it with three main routes: magic, combat and adventuring. So when you're on magic, the magic collection will be called. On combat the combat collection etc. So for each route there's one collection. 
 