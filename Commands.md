A brief overview of the COMMANDS provided by Dialogic. 

A COMMAND should begin a line, and can be followed by zero or more ARGUMENTS. ARGUMENTS can be free text, LABELs, or META data in the form of key-value pairs.

LABELs are a way of referring to existing things in the world. LABELs must be a single word (no spaces) and usually follow some form of CamelCasing.

META data is specified with key-value pairs using the following format: {key1=value1,key2=value2,key3=value3}.
Keys should never contain spaces. If a value contains a space, it must be enclosed in quotes, as follows:

````
{key1=value1,key2=value2,key3="a multi-word value"}
````
----------------

**CHAT**

Each section of text in a Dialogic script is known as a CHAT. Each CHAT has a unique LABEL and contains one or more COMMANDS. When a CHAT is run, each COMMAND is executed in order, until all have been run, or the system jumps to a new CHAT. 

```
CHAT TheLabel [OptionalMetaData]
````
Examples:
```
CHAT Start
SAY Hello
```
The CHAT command accepts options META data after its LABEL. This data can be used with the FIND command to search for a CHAT that matches desired criteria.
```
CHAT Start {hasPair=true, level=advanced}
SAY Hello
```

&nbsp;

**SAY**

SAY allows a character to speak. SAY is the _default_ command. If a line does not start with a command, than it is assumed  to be a SAY command.

```
CHAT LevelTwo
SAY Welcome to the table.
Welcome to the table.
```

**ASK**

ASK is for prompting the user, and is generally followed by one or more OPT commands. If no OPT commands are supplied, then a simple Yes/No pair is created.

```
ASK Would you like to play a hand?
```

**OPT**
OPT is used when prompting the user, and generally follows an ASK command. Each OPT specifies an option that the user can choose.

```
CHAT LevelOne
ASK Would you like to play a hand?
OPT Sure
OPT No Thanks
```

**DO**

**WAIT**

**FIND**

**GO**