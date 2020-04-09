Climinal: the basics
==========
The idea behind Climinal is to take the exact opposite strategy of **GNU readline**.

Readline is a complex framework, that gives the basic tools to make even crazy things in a 100% flexible way, but requires the user to do most of the job and the coding as well.

There is no automatic structure generation, in fact there is no structure at all, as the user can do whatever he wants.


**Climinal** is very different: it gives a pre-built flexible and customizable engine that takes care of almost everything is needed to implemente the desired CLI, leaving to the user the only task of defining the layout in a text (XML or JSON) file, and letting Climinal code generator make the rest of the job. It's fair enough to claim that Climinal is very focused on a specific style of CLI, but in a very flexible way, with the purpose of unloading the user from all the extra effort.


CLI structure: contexts, commands and parameters
------------

Climinal is based on a context tree, where each context has a predefined set of commands and a custom prompt. So to better clarify, different commands in different contexts.

Everything is derived from the main context (root context), and moving around contexts is easy to do. Every context has its own prompt and command list, so it's easy to understand where you are.

Commands can also be organized in trees, so giving the ability of defining subcommands within the same command.

The following picture shows the generic structure of the Context tree


[[images/Climinal_basic_tree.png]]


Here some definitions:

* a **Command** is a single command that can be executed by the CLI when its name is typed in the relevan context
* a **Context** is a container of commands, and it is used to have different views of available commands depending on current *active context*. Climinal provides an easy mechanism to switch from one context to the other. 
* a **Sub-command** is a specialization of a parent command, and gives the user the possibilities of adding more information about the specific sub-function that the user wants to use. A Sub-command is in fact a separate Command to its parent.
* a **Parameter** is the input data to be passed to the command. Values specified by the user are the actual data needed to implement the required actions

Each of the entities above require additional information to be defined:

* A Context requires a *prompt* to be displayed when executing while that context is active
* A Command or a sub-command requires a *name*, a *brief description* of the command, a *complete description* (aka *help*) of the command usage, and a *callback* to be called to execute the command action.
* A Parameter requires a *name* and a *description*. Furthermore, developer needs to specify whether a Parameter is mandatory to run a specific command, as well as the number of values that need to be specified.

Contexts
------------
*Contexts* are commands containers. That means that it specifies a prompt tp be shown at every line and a list of commands.
Since every *command* need to be within a *context*, the first node of the commands tree is in fact a *context*, known as **main context**.
Switching from one context to the other needs to be done through a command, that means that, except for the **main context**, all other contexts have a "command" as a parent in the tree.

Following rules apply to contexts:

* in a specified context, only commands (and related subcommands) that are directly contained in that context are available
* every context contains implicitly the following default commands, that do not have to be specified in the command tree:
    * ***exit***: exit from the current context
    * ***end***: go back to the main context
    * ***bye***: terminate the CLI application
    * ***history***: shows the history of previously-issued commands
* navigate from a context to another is achievable by executing commands:
    * *going down the tree*: execute the command or subcommand that connects the new context
    * *going up the tree*: execute the ***exit*** command
    * *going to the main context*: execute the ***end*** command 

Commands
-----------
*Commands* are the main entities in the commands tree, and are used to trigger actions (in the form of C/C++ code callbacks) defined by the developer. Command definition specifies the possible layouts of a single command line, and precisely define the interface between the user (who specifies parameters in the form of strings) and the developer (who receives the value specified at runtime in the form of a struct to be used in the command's callback.

Commands and sub-commands are treated exactly the same way, so from now on this Wiki will refer to both entities with the more generic term *Command*, unless explicitly specified.

Parameters
------------

Commands can be enriched with parameters, that are in fact the input data to be given to a specific command.
For example, say you have a command named *call* to perform a voice call. You can add the parameter ***number*** to specify what number to call.

In that case, your command would look like the following:
```
prompt> call number 01234567
```
In this case, the parameter name is "number", and it would require one value (01234567 in this example) to be specified at runtime after the parameter name, that is actually the number to be called.
Every command can have zero, one or multiple parameters associated.
For every parameter, the CLI designer has to specify whether it is a mandatory parameter: in that case, the CLI user has to specify the parameters and its associated value in order to run the related command.
There is no limitation on the number of parameters that can be defined for a command.

There is also possibility to have, for each command, a *default* parameter, that does not require a parameter name. The first string after the command itself will be interpreted as the default parameter.
Every command might have up to one default parameter; when calling the command, it has to be the very first parameter.

Back to the *call* example, if instead of defining a parameter named *number* we assume that the number is the default parameter, the command would then look like:
```
prompt> call 01234567
```
Please note that in this simple example, phone number is a *mandatory* parameter to address the recipient, so no matter whether implemented via default parameter or by definining "number", the relevant parameter is *required*.

Of course, a single user line could specify more than one parameter at a time. Let's introduce for example a *retry* parameter, that tells to the developer whether to implement an automatic retry in case the recipient is busy.
```
prompt> call number 01234567
prompt> call number 01234567 retry yes
prompt> call number 01234567 retry no
```
In that case, retry could be mandatory (in that case the first line won't be allowed), or not (assuming a default behaviour). Climinal is completely flexible, it's up to the developer deciding the level of flexibility allowed.

Say now that your platform supports more ways to address the call recipient (say for example you can call a *phone* number or a *contact*).
In that case you might have an additional parameter, called *contact* to call a specific contact in your contact list.
```
prompt> call number 01234567
prompt> call contact Barack
```
So you are using two separate parameters to specify a phone number or a contact name. Please note that, since every command is one-to-one related to a user callback that implements the functionality, both inputs will call the same developer's callback, so it is up to the developer implementing the logic to implement the call based on user input.
Of course every more clever logic is allowed: for example a developer could also add some code to the default parameter handling, allowing something like:
```
prompt> call 01234567
prompt> call contact Barack
prompt> call Donald retry yes
prompt> call number 76543210 retry no
```
These are all valid calls.

Sub-commands
------------
Let's start from the previous example.
If you've followed with attention the previous section, you will have for sure a question: what about if a distracted user calls the following line?
```
prompt> call contact Barack number 01234567 
```
Developer's callback will receive both a *contact* name and a *number*, that might or not be related to the same person to call.
It's clear that parameter coherence needs to be taken care by the developer, who has to implement parameters validity check.
Climinal provides an option to handle this case differently. Say that your "call" has two sub-commands: "number" and "contact". In that case you will have three separate commands: **call**, **call number** and **call contact**. This will result of course in calling three separate developer's callbacks, but in that case the callback will implicitly refer to the proper action. Let's give a name to the three developer's callbacks: *call_cbk()*, *call_number_cbk()* and *call_contact_cbk()*:
```
#Calling call_cbk()
prompt> call 01234567
#Calling call_contact_cbk()
prompt> call contact Barack
#Calling call_cbk()
prompt> call Donald retry yes
#Calling call_number_cbk()
prompt> call number 76543210 retry no
#Invalid command: this will call call_contact_cbk, but it's easy to check input validity
prompt> call contact Barack number 01234567
#Invalid command: this will call call_number_cbk, but it's easy to check input validity
prompt> call number 01234567 contact Barack 
```

Using *Sub-commands* has pros and cons: it requires additional callbacks to be written, but in general their implementation is easier, resulting in more readable code.
In simple examples like this, it is actually pretty much the same, but in complex scenarios Sub-commands could save tons of input validity checks and make the code more readable.