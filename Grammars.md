#### Grammars

Context-free grammars can be a useful way of generating structured variety in dialogs. To create grammars in Dialogic, you can use the SET command to define your rules. Here is a simple example:

```
CHAT MyGrammar {noStart=true}
SET start = <subject> <verb> <object>.
SET subject = I | You | They
SET object = coffee | bread | milk
SET verb = want | hate | like | love
SAY $start
````

The first line above sets the name for the Chat, as usual. Each of the lines starting with SET creates a new variable with the specified name (to the left of the equals) and value (to the right of the equals). Whenever we use one of those variables (as in the last SAY line), Dialogic looks it up and replaces it with its value. 

So, when we get to the last line, Dialogic looks for the variable called $start, and replaces it with the string "<subject> <verb> <object>". The less-than and greater-than signs tell dialogic that each of the words "subject", "verb" and "object" will also be rules to lookup. We look up subject and we get the string "I | You | They". As in other parts of the system, the '|' means OR, and so one of the 3 options will be selected. This process continues until all rules and variables are replaced, and there is only text.
Some of the outputs you might get include: 'I want love.' or 'They hate milk.' or 'You like coffee.'

Give it a try [on this page](http://138.16.162.16:8080/glint/) by pasting in your grammar, then pressing 'Validate' to check the syntax, then 'Execute' to run the last Command on the page (in this case, the SAY command).

-----------


&nbsp;