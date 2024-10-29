## The short version

### Editing

* Get an editor that lets you view explicit formatting/spaces. I suggest Notepad++ on Windows.
* Configure it to show whitespace/tab - Menu "View", "Show Symbol", "Show Whitespace and TAB". It'll show up as yellow dots (whitespace) and yellow bars (tab).
* Create your wonderful text, making sure you stop every line at column 80 or before.
* Don't use tabs, use spaces.
* Don't leave spaces at the end of lines! Make sure you don't have anything after column 80, and yes this includes tabs/spaces. (See? This is why you want to see the whitespace/tab characters.)
* Save it when you're done.

### Copy/pasting into the MUD

* There's second/third hand reports that mudlet's editor can mess with spaces even when copy/paste'ing, so use nexus to do the editing?
* Pop open the editor in nexus
* copy paste
* Save
* Check your scroll in-game!

### If you're copy/pasting into the game itself, and not an in-client editor)

* Either disable all of your aliases/system first, so your client/achaea doesn't substitute things
* .. or make sure each of your lines starts with a space, so it doesn't trigger alias matching.

## The long version

If you're like me (adrian/erikarn) then you're using a unix editor like vim, a unix client like tinyfugue, and you hit RETURN/ENTER before you hit the 80 column line limit. You know, like it's 1985. The in-game editor cheerfully gives you a format line that's 80 columns wide, and you need to know how to use the *save, *deleteline, *insertline, etc commands.

But if you're anyone else that uses a more recent client, you'll likely be using the in-client editor which lets you interactively edit things in a seemingly more natural way. You know, with cursor keys, cut and paste, all of that nice stuff.

Right until you want the text to be nicely formatted. You know, with indents, nicely wrapped lines and all of that stuff.

So here's what's going on behind the scenes and how to do it without large amounts of frustration.

Back in ye olde days of Achaea and MUDs in general, the normal text terminal dimensions were 80 columns by 24 lines (or sometimes 25 lines.) I'm not going to explain why here, that's a whole different deep dive.

So, by default, Achaea configured its line length to be 80 columns. Anything longer than 80 columns would be printed on a new line. You could configure this to larger numbers - or disable it entirely - and it would just keep printing a line until it hit the limit or the end of the line.

This is important for CONFIG PAGELENGTH - the page length is based on the number of individual lines Achaea has sent. This is how many lines it sends before it says "--MORE--" and asks you to type MORE to see, well, more. Achaea doesn't know what your MUD client is doing. So, if your MUD client wraps at 80 columns and Achaea sends 500 character long lines, it will send 25 of those 500 character long lines before it displays "--MORE--".

So, by default, all the help files in game, all of the city descriptions, journals, scrolls, etc were naturally formatted at 80 columns
because everyone was using the in-game editor and that told you where 80 columns were.

If you wanted to use an external editor, you could - but then when you're pasting into the game, you need to ABSOLUTELY make sure that your lines don't start with a '*' character or the game would interpret those as a command, and it'd mess up your text file. Also, since you're copy/pasting into your MUD client, it'll interpret everything you cut/paste into the game window itself as potential commands - so any lines that started with text that matched your aliases? Your aliases would start showing up in your copy/pasted text.

This is why Erikarn's writings in-game are always indented by two spaces - it makes sure that I don't accidentally trigger aliases when I write!

Now at some point a couple of things happened.

* The game changed the default line length to much bigger than 80 columns - I think it defaults to unlimited, and
* The IRE client (nexus, maybe the previous one too?) included an in-client editor, which popped up a text box for you to edit in.

Now, this is much, much easier to use. But, it hid the 80 column formatting - for good or for worse. It meant that people would start writing scrolls with potentially huge lines, which your client would wrap for you. This made it a bit more difficult to format things precisely how you wanted them to be formatted - what may look fine to you because of word wrapping would look totally different based on who is reading it on which client and using different window sizes.

Also as a side note - people would lose their edits if the client timed out before you submitted your long, long prose - and that also creates a lot of anger/frustration.

And as a second side note, because I love side notes - if you see help scrolls (like city help scrolls) where some text is formatted at 80 columns and some text is NOT formatted at 80 columns, now you know why. The 80 column stuff was likely written a long time ago, and the non 80 column stuff was written later.

So, people started editing stuff locally in a text editor and then copy/pasting it into their clients edit window. That way they can edit it how they want to, make sure the formatting is all good. However, unless you're really, really careful about how you edit it, it can look fine locally but not look fine when you paste it into your clients edit window and look at it in the MUD.