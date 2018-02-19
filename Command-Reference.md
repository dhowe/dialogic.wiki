

### An overview of the COMMANDs provided by Dialogic 

|  | &nbsp; |
| ------------- | ------------- |
| **COMMAND**  | Begins a line and may be followed by one or more ARGUMENTs  |
| **ARGUMENT**  | Is either free-text, a NUMBER, a LABEL, or a VARIABLE. Optional elements of commands are shown below within [square brackets]  |
| **NUMBER** |  Are either integers or decimals (1, 1.0, 1.3, -2.44) and, when describing _timing_, are expected to refer to _seconds_ |
| **LABEL** | Is a way of referring to an existing entity in the Dialogic system. Labels must be a single word (no spaces) and start with a letter or underscore. Labels usually follow some form of [CamelCasing](https://en.wikipedia.org/wiki/Camel_case). To create a new label (e.g. to name a new Chat), just use its name. To refer to an existing label (e.g. to jump to a Chat), prepend the # character to the name: `GO #TheChatName` |
| **VARIABLE** | Is preceded with a $. Variables generally originate from the game environment itself, but can be created, accessed or modified within Dialogic. Variables must be a single word (no spaces) and start with a letter or underscore.To create a new variable (e.g. via the SET command), just use its name. To refer to an existing variable (e.g. to SAY the variables value), prepend the $ character: `SAY The fiddle was $age years old.`  |
| **METADATA** | Is specified with KEY-VALUE pairs using the following format: `{key1=value1, key2=value2, key3=value3}`|
| **KEY** | Metadata keys must be a single word (no spaces) and start with a letter or underscore |
| **VALUE** | Metadata a number (1, 2.5, 0.2), a boolean (true, false), or a string without spaces  |



&nbsp;

**COMMAND**s begins a line and may be followed by one or more ARGUMENTs. 

**ARGUMENT**s can be free-text, NUMBERs, LABELs, or VARIABLEs. Optional elements of commands are shown below within [square brackets].

NUMBERs are either integers or decimals (1, 1.0, 1.3, -2.44) and, when describing _timing_, are expected to refer to _seconds_.

LABELs are a way of referring to existing things in the Dialogic system. Labels must be a single word (no spaces) and start with a letter or underscore. Labels usually follow some form of [CamelCasing](https://en.wikipedia.org/wiki/Camel_case). To create a new label (e.g. to name a new Chat), just use its name. To refer to an existing label (e.g. to jump to a Chat), prepend the # character to the name: `GO #TheChatName`

VARIABLES in Dialogic are preceded with a $. They generally originate from the game environment itself, but can be created, accessed or modified via Dialogic commands. Variables must be a single word (no spaces) and start with a letter or underscore.To create a new variable (e.g. via the SET command), just use its name. To refer to an existing variable (e.g. to SAY the variables value), prepend the $ character: `SAY The fiddle was $age years old.` 

METADATA is specified with KEY-VALUE pairs using the following format: `{key1=value1, key2=value2, key3=value3}`.

KEYs for metadata must be a single word (no spaces) and start with a letter or underscore. 

VALUEs for metadata can be a number (1, 2.5, 0.2), a boolean (true, false), or a string without spaces.
 
<!--
If a string VALUE contains a space, it _must_ be enclosed in quotes, as follows:
`{key1=12, key2=False, key3="a multi-word value"}`.
-->

&nbsp;

***

#### CHAT

Each section of text in a Dialogic script is known as a CHAT. Each CHAT has a unique LABEL and contains one or more COMMANDS. When a CHAT is run, each COMMAND is executed in order, until all have been run, or the system jumps to a new CHAT. 

The CHAT command accepts a required LABEL, followed, optionally, by metadata, which can be used with the FIND command to search for CHATs matching desired criteria.

```
CHAT TheLabel [OptionalMetaData]
````

Example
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
[SAY] FreeText [OptionalMetaData]
````

Example
```
CHAT LevelTwo
SAY Welcome to the table.
Thanks for coming
SAY I feel lucky {size=large}
```

***


#### ASK

ASK is for prompting the user, and is generally followed by one or more OPT commands. If no OPT commands are supplied, then a simple Yes/No pair is created.

The ASK command accepts free text, optionally followed by metadata, which can be used to control various display parameters.

```
ASK FreeText [OptionalMetaData]
````
Example
```
ASK Would you like to play a hand?
```

***


#### OPT

OPT is used when prompting the user, and generally follows an ASK command. Each OPT specifies an option that the user can choose.

```
[OPT] FreeText [#LABEL]
```

Example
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

***


#### DO

DO is used to trigger actions (animations, transitions, sounds, etc.) in the game environment. The DO command accepts a label, optionally followed by metadata, which can be used to supply arguments to the triggered action.
```
DO TheLabel [OptionalMetaData]
```
Example
```
DO LoseGrimace [strength=5]
```

***

#### GO

GO accepts a single LABEL used to specify the next CHAT to jump to.
```
GO TheLabel
```
Example
```
GO Chat27
```

***


#### FIND

FIND is used to do a fuzzy search for the next CHAT, according to supplied criteria. The FIND command accepts any number of metadata key-value pairs specifying criteria to match. The highest scoring CHAT that does not violate any of these criteria is located, and the system then branches to this CHAT.
```
FIND MetaData
```
Example
```
FIND {day=monday,level=10,emotion=happy}
```

***


#### WAIT

WAIT is used to pause for a period of time. The WAIT command accepts a single number specifying the time to wait in seconds. 
```
WAIT Number
```
Example
```
WAIT 3.5
```

***

&nbsp;
