# Database Structure

Write about you modelled your database.

## What data types are you using based on your input fields?
Strings and arrays. I just use strings for the names and descriptions. Then I use arrays to assign categories to each object. With these arrays I can make sure the right objects will be rendered on the results page. 

## How did you structure your database (datamodel)?
I made a database called 'runescapeNpcs' with 3 collections inside them called 'adventuring', 'combat' and 'magic'. In each of these collections there are objects with name, description, img and category. These objects will eventually be rendered on the results page. It depends which ones will be shown based on the choices you made on the page before. 

![image](https://user-images.githubusercontent.com/112871518/224580515-e381ddff-299b-4d83-bb25-fcdcbd14624b.png)