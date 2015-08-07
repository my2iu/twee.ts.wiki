# Passages

Passages are specified by starting a line with the symbols `::` followed by the title of the passage. The text starting on the line after the passage title makes up the text of the passage.

```
:: Passage Title

This is the text of the passage.
```


## Tags

When specifying the passage title, you can supply some additional information about the passage in the form of tags. Tags are written after the title, and are in the form of a small snippet of text inside `[` and `]` symbols:

```
:: Passage Title [tag1] [tag2]
```

Tags can be in the form of a text label, like `silent` or `popup` or they can be in the form of a key-value pair separated by an equals sign like `count=5`.

Some tags have a meaning to the Twee.ts game engine. Applying these tags to a passage affects how a passage is displayed.

- `silent` is used when a passage should not be displayed. It is useful when a passage contains only code.
- `popup` causes the passage to appear as a popup window over the current passage and not replace the current passage.
- `nocheckpoint` tells Twee.ts not to start a new checkpoint when the passage is displayed. `silent` and `popup` passages automatically add the `nocheckpoint` tag to the passage during processing of the passage.

Your story can use its own tags to influence how a passage is processed by the Twee.ts engine.



## Template Syntax

Typescript code can be mixed into your passages by putting the code between `<%` and `%>` symbols. When switching between passage text and code, Twee.ts will automatically start a new Typescript statement. As a result, when using `if`, `while`, or other such statements, you should wrap your blocks with `{` and `}` braces.

```
The code below is faulty 

<% if (hasKey) %>
   You unlock the door.
```

```
This code properly uses braces. 

<% if (hasKey) { %>
   You unlock the door.
<% } %>
```

If you want to display the result of a Typescript expression, you should place the expression between `<%=` and `%>` symbols. Twee.ts will automatically escape any HTML symbols that are shown there. If you would like to output HTML symbols and do not want your output escaped, you should place the expression between `<%==` and `%>` symbols.   


## Markdown

Twee.ts passages are written using Markdown syntax. Here is what you need to write for some common formatting options:

###Paragraphs and Whitespace

Blocks of text that are on adjacent lines are automatically grouped together into a paragraph. To start a new paragraph, put a blank line between blocks of text.

```
One line.
This line is part of the same paragraph.

This line will start a new paragraph.
```

When intermixing code with Markdown text, code sections do not count as being a blank line.

```
Some text.
  <% %>
This text will be part of the same paragraph, even though the line above contains no Markdown text.
```


###Headings

Put a # at the start of a line to make the line a heading. Use more than one # to indicate subheadings.

```
#This is a heading

## This is a sub-heading
```




##Advanced Topics Reference for Passages

Markdown
HTML in game
template language
  code is executed to create the Markdown. Not later in links etc. (important for vars and stuff in links, also, you can't style the Markdown output until after all the Markdown is generated)
  two blank lines for paragraphs don't include code
  blank space before and after passage are eliminated
tags - tag methods, tags during passage processing
this and Passage
links?

-----


#Loading, Saving, and Undo

In order to support saving games and undoing moves, you need to tell Twee.ts how to save progress in the game. You do this with the story.registerSaveHandlers() method. With this method, you tell Twee.ts about all the variables that need to be saved and about how to load them back afterwards. For example, if your game has two variables named `var1` and `var2`, then you would write the following code to tell Twee.ts how to save those variables:

```
story.registerSaveHandlers(
   () => [var1, var2],
   (checkpoint) => [var1, var2] = checkpoint
);
```


##Advanced Topics Reference

checkpointing mechanism
randomness and checkpointing
what's allowed in a checkpoint
disabling undos
forcing a new checkpoint in the middle of passage processing?


------

#Passage References

[put this after the function section?]


In your game, you may need to store passages in variables or refer to different passages in your code. In long programs, it is common to have many passages and to sometimes spell the names of passages incorrectly. To avoid this problem, Twee.ts has a special object called `book` that has a reference to all your passages. If you use this `book` object to refer to your passages, Twee.ts can automatically check the spelling of your passages. For example, if you have a passage named `introduction` such as in the passage below

```
:: introduction
It was a dark and stormy night. I was scared.
```

Then, you can refer to that passage in your code using `book.introduction`

```
let startPassage = book.introduction;
```

If the name of your passages contains spaces or unusual symbols, those characters will be replaced with underscores (_) in the book. For example, the passage below is named `Don't go into the woods at night`

```
::Don't go into the woods at night

I stopped at the edge of the forest. I remembered the warnings. "Don't go
 into the woods at night," they said. But I had to find Ralfie. What could go wrong?
```

to refer to the passage in code, you would write `book.Don_t_go_into_the_woods_at_night`

```
let p = book.Don_t_go_into_the_woods_at_night;
```

Advanced Topics Reference

passage namespaces
local passages
allowed characters
initialization order

------

#Functions

Twee.ts provides several functions that you can use in your code.





functions
Story
  addLoadListener(fn: ()=> void) 


	registerSaveHandlers(save: () => any, restore: (any) => void)


	findPassage(name: string) : Passage
canonicalizePassageName(base: string, name: string) : string



-----


###function passage() : Passage

Returns the current passage. If the passage being displayed has been included from another passage, then the passage() function return the parent passage, not the included one.

```
::Fruitstand

The fruitstand only sells apples.
<% include(p.apples); %>

::apples
There are many different kinds of apples here.

You are in <%= passage().name %>
<% // passage() returns Fruitstand
%>
```

to-do: check for `name` field

###function previous() : Passage

to-do: check if `previous` is in checkpoint

Returns the previous passage. This function returns the passage that was displayed previously before the player clicked on a link to show the current passage.

###function visited(passage: Passage) : number

Returns the number of times that a passage has been displayed. Unlike other passage functions, the visited() function counts passages that have been included.


###function include(passage: Passage) : PassageOutput

Includes the content of another passage in this passage.

###function fallthrough(passage: Passage) : PassageOutput

Includes the content of another passage in this passage and changes the "current passage" to be that new passage. This function is useful for situations where you want to run some code when a link is pressed to decide which passage to go to.

```
:: Corridor
Do you [[open the door]]?

::open the door
<% 
if (doorIsLocked) {
   fallthrough(p.locked);
} else {
   fallthrough(p.open);
} 
%>

::locked

The door is locked. It doesn't budge when you try to open it.

::open

The door creaks loudly as it swings open.
```


###function popup(passage: Passage) : void

Displays the text of a passage in a popup window instead of replacing the current passage.

to-do: does current passage change? what about with popup tag? I think not.

###function fnlink(fun : () => void) : string

Creates a link that when clicked causes the function `fun` to run. The same behavior can be created by having a link go to a passage with a `[silent]` tag. Using a function link allows you to embed the code for the link directly in the original passage, which might be more compact and easier to read in some situations.

```
To increase your stats, click [here](<%= fnlink(() => { stats = stats + 1; })%>)
```

###function runAfter(fun : () => void) : void

When showing a passage, the code for creating the passage text is run entirely first. Then, the passage text is converted to HTML and showed on the screen. In order to implement some sort of custom special effect, you you want to manipulate the HTML of the passage. You can't do this directly in the code for the passage because it is run before the HTML is created and showed on-screen. With the `runAfter()` function, you can supply some code in the form of a function that can be run after the passage is displayed. You can manipulate the HTML of the passage or perform other such effects there.

------

# Programming Larger programs

hierarchical passages
multiple files
debugging


recipes
- disappearing text
- sound and music
- advanced formatting

silent and popup passages

other: hidden and appearing text
comments
debugging
overview of game model

