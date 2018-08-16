
[CHAT](#chat), [SAY](#say), [ASK](#ask), [OPT](#opt), [DO](#do), [GO](#go), [FIND](#find), [WAIT](#wait), [SET](#set), [and others](#custom-commands)

| &nbsp; | &nbsp; |
| ------------- | ------------- |
| **COMMAND**  | Begins a line and may be followed by one or more ARGUMENTs  |
| **ARGUMENT**  | Is either _free-text_, a NUMBER, a LABEL, a VARIABLE or METADATA |
| **NUMBER** |  Is either an _integer_ or a _decimal_ (1, 0.5, 1.0, 1.3, -2.44) and, when describing time durations, is expected to refer to _seconds_ |
| **LABEL** | Is a way of referring to an existing entity in the system, like a Chat. Labels must be a single word (no spaces) and start with a letter or underscore. To create a new label (e.g. to name a new [CHAT](#chat)), just use its name. To refer to an existing label (e.g. to jump to a Chat), prepend the <code>#</code> character to the name: `GO #TheChatName` |
| **SYMBOL** | Preceded by a $. Symbols (or variables) generally originate from the game environment itself, but can be created, accessed or modified within Dialogic. To create a new symbol (e.g. via the [SET](#set) command), just use its name. To refer to an existing variable (e.g. to [SAY](#say) the variables value), prepend the <code>$</code> character: `SAY The fiddle was $age years old.`  |
| **CHOICE** | Refers to groupings of words or phrases to be randomly chosen at runtime (this is one way of adding generative elements to dialogs). To create a new choice grouping use parentheses and the OR operator <code>&vert;</code> as follows: <code>(choiceA &vert; choiceB &vert; or choiceC)</code> |
| **METADATA** | Is specified with KEY-VALUE pairs using the following format: `{ key1=value1, key2=value2, key3 = value3 }`|
| **KEY** | Metadata _keys_ must be a single word (no spaces) and start with a letter or underscore |
| **VALUE** | Metadata _values_ may be a Number, a Boolean (true, false), or a _string_ (no spaces)  |
| **ACTOR** | A pre-defined entity to which commands (SAY, DO, ASK, etc.) can be assigned.  |

<!--
If a string VALUE contains a space, it _must_ be enclosed in quotes, as follows:
`{key1=12, key2=False, key3="a multi-word value"}`.
-->

&nbsp;

***

#### CHAT

Each section of text in a Dialogic script is known as a CHAT. Each CHAT has a unique LABEL and contains one or more COMMANDS. When a CHAT is run, each COMMAND is executed in order, until all have been run, or the system branches to a new CHAT. 

The CHAT command accepts a required LABEL, followed, optionally, by metadata, which can be used with the FIND command to search for CHATs matching desired criteria.

```
CHAT TheLabel [OptionalMetaData]
````

##### Example
```
CHAT Start
SAY Hello
 
CHAT PartTwo {hasPair=true,level=advanced}
SAY I've got a pair!
```

***


#### SAY

SAY allows a character to speak. SAY is the _default_ command. If a line does not start with a command, than it is assumed  to be a SAY command.

The SAY command accepts free text, optionally followed by metadata, which can be used to control various display parameters.

```
SAY FreeText [OptionalMetaData]
````

##### Example
```
CHAT LevelTwo
SAY Welcome to the table.
Thanks for coming
SAY I feel lucky {size=large}
```

In multi-speaker environments, SAY commands (also ASK, DO, and others) can be assigned to a specific ACTOR, which may or may not be the default actor. If no actor is specified, then the default actor is used. To specify a different actor than the default, add the actor's name to the metadata, or prepend it followed by a colon to the command, as follows:

```
CHAT Game
Jane:SAY Welcome to the table.
Chen:SAY I feel lucky {size=large}
Chen:DO #SnapFingers
Chen:ASK What are the stakes?
```

As the SAY command is optional, it can be omitted with actors as well:

```
CHAT Game
Jane: Welcome to the table.
Chen: I feel lucky tonite {size=large}
Jane: You are going down! {style=loud}
```

***

#### ASK

ASK is for prompting the user, and is generally followed by one or more OPT commands. If no OPT commands are supplied, then a simple Yes/No pair is created. ASK pauses the current chat, after which it waits for a ChoiceEvent object to be returned from the application. Based upon the ChoiceEvent data (specifying which option was selected), the chat will then go to the next chat specified. When that next chat has completed, control returns to the chat containing the ASK/OPTs.

The ASK command accepts free text, optionally followed by metadata, which can be used to control various display parameters.

```
ASK FreeText [OptionalMetaData]
````
##### Example
```
ASK Would you like to play a hand? {speed=fast}
```

***


#### OPT

OPT is used when prompting the user, and generally follows an ASK command. Each OPT specifies an option that the user can choose.

```
OPT FreeText [#LABEL]
```

##### Example
```
CHAT LevelOne
ASK Would you like to play a hand?
OPT Sure
OPT No Thanks

CHAT Level2
ASK Would you like to a different game?
OPT Sure #ChooseGame
OPT No Thanks #Goodbye
```

If no label is provided for an OPT command, the specified text is output and the chat simply continues with any subsequent commands.

***

#### DO

DO is used to trigger actions (animations, transitions, sounds, etc.) in the game environment. The DO command accepts a label, optionally followed by metadata, which can be used to supply arguments to the triggered action.
```
DO TheLabel [OptionalMetaData]
```
##### Example
```
DO #LoseGrimace {strength=5}
```

***

#### GO

GO accepts a single LABEL used to specify the next CHAT to jump to.
```
GO TheLabel
```
##### Example
```
GO #Chat27
```

***


#### FIND

FIND is used to do a fuzzy search for the next CHAT, according to criteria that you supply. The FIND command accepts any number of metadata key-value pairs specifying constraints to match. The highest scoring CHAT that does not violate any of the constraints is located, and the system then branches to this CHAT. 

Normally, CHATs will match a constraint if they do not have the given key in their metadata _or_ it is present and matches. Prepending the strict operator (!) to a key signifies that the key MUST be both present _and_ matching. 

FIND allows comparison operators in its metadata, including: >, <, >=, <=, != (not equal), ^= (startsWith), $= (endsWith), and *= (matches). 

```
FIND MetaData
```
##### Example
```
FIND {day=monday,level=10,emotion=happy}
FIND {day!=monday,level>=10,emotion^=h}
FIND {day!=monday,level<10,emotion*=(happy|excited)}

FIND {emotion=happy} // if 'emotion' key exists, it must equal 'happy'
FIND {!emotion=happy} // 'emotion' key MUST exist and must equal 'happy'
```

Note that the fuzzy search algorithm used to find the optimal chat will not return an empty set. Instead it will relax the given constraints until a match is found (or it will throw an exception). However, if this is not the desired behavior, prepending the double-strict operator (!!) to a key will ensure that the constraint will never be relaxed. 

````
FIND {!!emotion=happy} // 'emotion' key MUST exist, must equal 'happy', and will not be relaxed
````

***


#### WAIT

WAIT is used to pause for a period of time. The WAIT command accepts a single number specifying the time to wait in seconds. If no time is specified, the system will wait until it receives a ResumeEvent, after which it will continue with the current chat.
```
WAIT Number
```
##### Example
```
WAIT 3.5
```

***

#### SET

SET is used to create or modify a variable. Variables generally originate from the game environment itself, but can also be created, accessed or modified within Dialogic. 
```
SET Label = Value
```
##### Example
```
CHAT c1
SET Rounds = 2
SAY You have completed $Rounds levels
```

You can also use SETs to create [context-free grammars](https://github.com/dhowe/dialogic/wiki/Grammars)

##### Scoping

Variables created as above are scoped _to the_ CHAT itself. To create (or change) a global variable, 
prepend the dollar sign (on the left-side of the '=') as follows:

```
CHAT c1
SET $GameLevel = 2
```

If you have a set of variables that you want to share between many chats, you can define them in a single chat with the metadata tag "preload=true". This will ensure that these variables are placed in the global scope _before_ any other chats are run:

```
CHAT setSomeVars {preload=true}
SET $a = hello
SET $b = dog
SET $c = 12
```



##### Bracketing

Variables next to punctuation are generally not a problem (see the first two-examples below). However, sometimes it is necessary to mark the end of a variable, which you can do with parentheses (as in the 3rd example below).

```
CHAT c1
SAY Welcome to Level $GameLevel.
SAY Welcome to the Level $GameLevel!
SAY Welcome to Level ($GameLevel)-part2
```

##### Variable Transformations
Variables can be transformed, just like any other dynamic text in Dialogic. For more info, [see Transformations](/dhowe/dialogic/#transformations)

***

&nbsp;


#### Custom Commands

Dialogic can be easily extended with custom commands. To do so, you need first to create a subclass of Dialogic.Command that implements the functionality you need. Then register its name and class definition as part of your configuration object, as follows:

 ```C#
 var myConfig = new MyAppConfig();
 myConfig.commands = new List<CommandDef> {
   new CommandDef("CUST", typeof(myNamespace.MyCustomCommand))
 };
runtime = new ChatRuntime(myConfig);
 ```

&nbsp;
