# Progressive Enhancement

Progressive enhancement is a method in programming where you make sure your website is still working properly if JavaScript is disabled. Some websites get completely broken once you disable JavaScript. I intend to make my website progressively enhanced so my website will work in every state.

Sadly, most big websites just completely break when disabling JavaScript. Twitch and YouTube for example don't show anything. Twitch just infinitely loads and YouTube shows empty thumbnails with no text whatsoever.

![image](https://user-images.githubusercontent.com/112871518/224990131-215ae53c-b475-43ea-9149-d866864922bc.png)
![image](https://user-images.githubusercontent.com/112871518/224990171-1ec61a62-0e82-4ddc-9b2e-6ff320553534.png)

Twitter gives you a message popup saying you need to enable JavaScript to continue. The site simply doesn't work without it, so it tells you to enable it. Not a bad solution if JavaScript is absolutely necessary for a site to be working.

![image](https://user-images.githubusercontent.com/112871518/224990289-0e015f81-396c-45de-8b4a-c26a33f44cd7.png)

Netflix has a  decently good fallback. The site does not break and does not show a popup message. Instead it still shows every tv show and movie on the home page. Sadly though, you can't scroll through the shows and almost every button doesn't do anything anymore. And once you click on a show.. Welcome black screen!

![image](https://user-images.githubusercontent.com/112871518/224990690-c4e3e9bc-8fed-4252-a4ef-56ce423f0333.png)

## PE in my project
I made sure my website doesn't break entirely when turning off JavaScript. Sadly, there is no real way to get my site to fully work without JavaScript, since it HAS to get data from a database. That being said, I can make sure. 