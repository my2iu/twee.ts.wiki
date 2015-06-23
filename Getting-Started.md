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


