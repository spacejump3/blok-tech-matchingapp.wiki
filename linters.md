# Linters

Write about how you implemented linters and how you researched them.

## What linters did you research and why did you chose a specific linter to install into your project?
I looked at prettier, since that one was recommended and seemed easy to use. I did come across issues with it. For example, I tried to make prettier lint and format my code everytime an autosave occurs. For some reason this didn't seem to work for me. Instead I hae to write code and every once in a while use prettier to lint and format my code. Luckily I did find a solution for this one by, you guessed it, googling it. I found out I hadn't set prettier as my standard formatter, so nothing would happen. Once it's checked it worked!

## How are your linters and formatters being used? Through NPM run script? With an extension in your code editor?
I use prettier as an extension in VSC. If I use it as an extension it just works a lot better. I can set it up so my code formats everytime I save for example. If I had used the terminal, I would need to run commands from the terminal constantly to format, which gets tiring I imagine.

## How did you configure the linters and what rules are you using?
I made sure lines in JavaScript will always end with ";", and that the print width is 800 instead of the standard 80. In my <form> I added a bunch of attributes next to each other, but I noticed prettier formatted it line by line. I actually felt like this made my code look worse. So I found out the option print width is the one to blame here. Setting that to a high number makes sure the attributes will show next to each other.

![prettier](https://user-images.githubusercontent.com/112871518/224844045-8a7902ba-1470-44b1-a04f-352917649adc.png)

Some people may like having attributes under each other, but to me it just adds unnecessary lines to a html document. I mean, you can already see that almost the entire html document is readable on a single page with print width 800. On the other one though, you'd have to scroll up and down constantly.