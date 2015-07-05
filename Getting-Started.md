# Getting Started with Twee.ts

Twee.ts is designed so that you do not need a special compiler program to create your game. A Twee.ts game is a webpage that will assemble its parts and run itself automatically when you open it a web browser.

A Twee.ts webpage is normally run from the Internet. When you are working directly with the Twee.ts files stored on your local computer though, your web browser may need to be specially configured to let Twee.ts run.

- Internet Explorer (versions 9+) does not need any changes
- Chrome needs to be started with the `--allow-file-access-from-files` option
- other web browsers will not run the Twee.ts game unless the Twee.ts files are served from a web server before they will work

Then, you can open the `start.html` file in your web browser and your Twee.ts game will start. Writing your game involves modifying the contents of this `start.html` file or associated files like `main.twee-ts`.

## Passages

A Twee.ts game is divided up into passages. A passage is made up of paragraphs of text and some choices you can click on. When you make a choice, the game will show you a different passage describing what happened.

To write a passage of text for your game, you need to edit the file `main.twee-ts`. You will see that there is already one passage there:

```
::Start

Put your story here.
```

Every passage needs to have a name. You specify a name by using two colons `::` and then writing the name of the passage afterwards.

```
:: Passage Name
```

On the lines afterwards, you put all the text that should appear in the passage.

```
:: Passage Name

This is a paragraph of text for the passage.
```

The text follows the [Markdown format](https://help.github.com/articles/markdown-basics/). To create a heading, you put a `#` at the start of a line. To create a paragraph, you need to put a blank space between your text. More details about Markdown can be found at the Markdown link provided above.

```
:: Happy Passage
# Happiness

Ebullient clouds of pure technicolor joy wrap and cuddle you. You smile 
in their warm embrace.
The happiness wells up inside of you until it bursts forth.

"I love you!" you shout.
```

When that passage is shown in the game, it will look like this:

>#Happiness
>
>Ebullient clouds of pure technicolor joy wrap and cuddle you. You smile in their warm embrace. The happiness wells up inside of you until it bursts forth.
>
>"I love you!" you shout.

If you want to include more complex text formatting, Markdown syntax also allows you to insert HTML code directly into your passage text.

##Links and Choices

When you start a Twee.ts game, the passage named `Start` is always shown first. To show other passages, you need to show choices or links to other passages in the text.

Links to other passages can be written in two ways.

The first is to write the name of a passage inside `[[ ]]` symbols. This will show the text inside the square brackets in the text as a link. When that link is clicked, the passage with the same name as the text will be shown. The example below shows a link saying `Castle of Doom`. When that linked is clicked, the passage named `Castle of Doom` will be shown.

```
::Start
Do you dare enter the [[Castle of Doom]]?
```

The second way is when you want the text shown for the link to be different from the name of the passage where the link goes. You still use two square brackets for the links `[[ ]]`. Inside the square brackets though, you write 

1. the text that you want to show in the text
2. then you write `->`
3. and then you write the name of the passage where you want the link to go

Below is an example showing a link that says `Follow the sign directions`. Clicking on the link will take you to the passage named `Castle of Doom`.

```
:: Sign
The sign says, "this way to the super happy fun castle."

[[Follow the sign directions -> Castle of Doom]]
```

## Code

For writing more complex logic in your game, Twee.ts allows you to include Typescript code in your game. Typescript code is the same as JavaScript, but it includes some extra features that helps prevent errors in your game.

The simplest way to include Typescript code in your game is to simply add the code to the `start.html` file. At around line 20, you should see a section that looks like this:

```
		<script type="typescript" data-filename="_.ts">
			// You can put Typescript code for initializing your game
			// directly here (or in external Typescript files)
		</script>
```

You can insert your own code between the two script tags. For example, to make a variable for remembering how many coins you have, you would write

```
		<script type="typescript" data-filename="_.ts">
			// You can put Typescript code for initializing your game
			// directly here (or in external Typescript files)
			var coins = 0;
		</script>
```

You can also add Typescript code to your passages. To mix Typescript code in with your passage text, you need to surround the code with the tags `<%` and `%>`. For example, the following passage displays different things depending on how many coins there are.

```
::Candy machine

There is a candy machine where you can insert coins and get candy.

<% if (coins == 0) { %>
   You don't have any money to put in the machine.
<% } %>
```

If you want to display the value of a Typescript variable or expression, you can wrap the code with the `<%=` and `%>` tags.

```
::Wallet

You check your wallet. You have <%= coins %> coins.
```