A brief overview of the COMMANDS provided by Dialogic. A COMMAND should begin a line, and can be followed by zero or more ARGUMENTS.

----------------

**CHAT**

Each section of text in a Dialogic script is known as a CHAT. Each CHAT has a unique name and contains one or more COMMANDS. When a CHAT is run, each COMMAND is executed in order, until all have been run, or the system jumps to a new CHAT.

The CHAT command 

```
CHAT Start
SAY Hello
```

**SAY**

SAY allows a character to speak. SAY is the _default_ command. If a line does not start with a command, than it is used b the system to be a SAY command.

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