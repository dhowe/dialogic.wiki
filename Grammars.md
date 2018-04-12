#### Grammars

Context-free grammars can be a useful way of generating structured variety in dialogs. To create grammars in Dialogic, you can use the [SET](https://github.com/dhowe/dialogic/wiki/Command-Reference#set) command to define your rules. Here is a simple example:

```
CHAT MyGrammar {noStart=true}
SET start = <subject> <verb> <object>.
SET subject = I | You | They
SET object = coffee | bread | milk
SET verb = want | hate | like | love
SAY $start
````

The first line above sets the name for the [CHAT](https://github.com/dhowe/dialogic/wiki/Command-Reference#chat), as usual. Each of the lines starting with SET creates a new variable with the specified name (to the left of the equals) and its value (to the right of the equals). Whenever we use one of those variables (as in the last SAY line), Dialogic looks it up and replaces it with its value. 

So, when we get to the last line, Dialogic looks for the variable called $start, and replaces it with the string "<subject> <verb> <object>". The less-than and greater-than signs tell dialogic that each of the words "subject", "verb" and "object" will also be rules to lookup. IF we look up 'subject', we get the string "I | You | They". As in other parts of the Dialogic, the '|' means OR, and so one of the 3 options will be selected with equal probability. This process continues until all rules and variables are replaced, and there is only text remaining.

Some of the outputs you might with the above grammar include: 'I want love.' or 'They hate milk.' or 'You like coffee.'

You can give it a try [on this page](http://138.16.162.16:8080/glint/) by pasting in your grammar, then pressing 'Validate' to check the syntax, then 'Execute' to run the last Command on the page (in this case, the SAY command).

&nbsp;

If you don't like typing SET all the time, you can set the Chat's default-command to 'SET' so that it knows to use SET (instead of the usual SAY) when the line does not start with a command. Here is the same grammar as above, with this one change:

````
CHAT MyGrammar {noStart=true,defaultCmd=SET}
start = <subject> <verb> <object>.
subject = I | You | They
object = coffee | bread | milk
verb = want | hate | like | love
SAY $start
````



&nbsp;