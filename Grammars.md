Context-free grammars can be a useful way of generating structured variety in dialogs. To create grammars in Dialogic, you can use the [SET](https://github.com/dhowe/dialogic/wiki/Command-Reference#set) command to define your rules. Here is a simple example:

```
CHAT myGrammar {noStart=true}
SET start = $subject $verb $object.
SET subject = I | You | They
SET object = coffee | bread | milk
SET verb = want | hate | like | love
SAY $start
````

The first line above sets the name for the [CHAT](https://github.com/dhowe/dialogic/wiki/Command-Reference#chat), as usual. Each of the lines starting with SET creates a new variable with the specified name (to the left of the equals) and its value (to the right of the equals). Whenever we use one of those variables (as in the last SAY line), Dialogic looks it up and replaces it with its value. 

So, when we get to the last line, Dialogic looks for the variable called $start, and replaces it with the string "$subject $verb $object.". The '$' character tells dialogic that each of the words "subject", "verb" and "object" will also be rules to lookup. If we look up 'subject', we get the string "I | You | They". As in other parts of the Dialogic, the '|' means OR, and so one of the 3 options will be selected with equal probability. This process continues until all rules and variables are replaced, and there is only text remaining.

Some of the outputs you might with the above grammar include: 'I want love.' or 'They hate milk.' or 'You like coffee.'

You can give it a try [on this page](http://rednoise.org:8082/dialogic/editor/) by pasting in your grammar, then pressing 'Validate' to check the syntax, then 'Execute' to run the last Command on the page (in this case, the SAY command).

&nbsp;

#### MORE OPTIONS

If you don't like typing "SET" all the time, you can set the Chat's default-command, so that it will use SET (instead of the usual SAY) when the line does not start with a command. 
Here is the same grammar as above, with this one change:

````
CHAT myGrammar {noStart=true,defaultCmd=SET}
start = $subject $verb $object.
subject = I | You | They
object = coffee | bread | milk
verb = want | hate | like | love
SAY $start
````

#### Operators
Two useful operators for longer grammars are += and |=. The first appends text to the variable's value as follows:

````
SET greeting = hello
SET greeting += and good evening

// this is the equivalent of 

SET greeting = hello and good evening
````

The second appends an additional choice to the variable:

````
SET greeting = hello
SET greeting |= good evening

SAY $greeting // result: either "hello" OR "good evening"
````

#### Scoping
The variables you create in a chat with SET are scoped to the CHAT itself. This means that you don't have to worry about overwriting rules in another chat which might have the same name. However, sometimes you actually do want to access a variable from another chat... You can do this by preceding the variables with the chat's label. In the example below, I create two chats, then call variables in the first from the second.

````
CHAT chat1
SET start = $subject $verb $object.
SET subject = I | You | They
SET object = coffee | bread | milk
SET verb = want | hate | like | love
SAY $start

CHAT chat2
SET start = Hello
SAY $start
SAY #chat1.start
````

Running chat2 will generate two lines of output:
````
Hello 			 // from the 1st chat, and
They love bread. // or something similar, from the 2nd
````

#### Grouping

Like in other parts of Dialogic, you can use parentheses to group OR commands. For example, the three lines below have different meanings:

````
SET start =  $A | $B | $C
SET start = ($A | $B)  $C 
SET start =  $A  ($B | $C)
````

The first chooses between A, B, and C with equal probability. The second chooses _first_ between A and B, then appends C. The third starts with A, then chooses B or C.

In the following example, the parentheses allow one to choose between different kinds of subjects, followed by the verb and object.

````
SET start = The ($human-subject | $alien-subject) $verb $object.
````

#### Functions
You can call functions on variables and groups in your grammar as well. These will be executed _after_ all substitutions are made, and can be the usual string functions:

````
SAY the (cat | dog | artichoke).ToUpper()!

// -> 'the CAT!' OR 'the DOG!' OR 'the ARTICHOKE!'
````

or one of the Dialogic-specific extension functions. 
For example:

````
SAY (cat | dog | artichoke).articlize()?

// -> 'a cat?' OR 'a dog?' OR 'an artichoke?'
````
<!--
````
SAY (cat | dog | artichoke).articlize().capitalize()?

// -> 'a cat?' OR 'a dog?' OR 'an artichoke?'
````
-->

&nbsp;