# Node: Wizard

Required: Yes

This is the root XML node in which all other objects are contained.

## Attributes

None

## Child Nodes

General
Variables
Functions
Commands

# Node: General

Required: Yes

This node defines the general settings for your wizard.

## Attributes

Name	| Required?	| Description	| Default Value
------- | ------------- | ------------- | --------------
title	| Yes           | Title of the wizard | N/A
log     | No            | Path to log file | %temp%\\[definition file name]_[timestamp].log
width   | No            | Width of GUI window | 640
height  | No            | Height of GUI window | 480

## Child Nodes

None

# Node: Variables

Required: No

Store variables here that can be re-used anywhere within the definition file. Individual var elements will be defined as children under the variables node.

## Attributes

None

## Child Nodes

Var

# Node: Var

Required: No

This node defines a single variable.

Variables are referenced elsewhere in the definition file by using \[\[name\]\] in place of part or all of a string.

If an undefined variable is referenced, an empty string will be returned.

Environment variables can be used without having to define them in your XML. See [Environment Variables](https://github.com/mambojuice/XWING/wiki/Variables-and-Functions#environment-variables)

## Attributes

Name   | Required?	| Description    | Default Value
-------| -------------- | -------------- | ----------
name   | Yes            | Name of the variable | N/A
value  | No             | Value of the variable. Not required if setting value in inner text. | N/A

## Inner text

Value of the variable. If both inner text and the "value" attribute are defined, inner text takes precedence.

## Child Nodes

None

# Node: Functions

Required: No

Store functions here that can be re-used anywhere within the definition file. Individual function elements will be defined as children of the functions node.

## Attributes

None

## Child Nodes

Func

# Node: Func

Required: No

This node defines a single function.

Function results are referenced elsewhere in the definition file by using {{name}} in place of part or all of a string.

If an undefined function is referenced, an empty string will be returned.

## Attributes

Name    | Required? | Description      | Default Value
------- | --------- | ---------------- | --------------
name    | Yes       | Name of the variable | N/A
action  | Yes       | Valid [function action.](https://github.com/mambojuice/XWING/wiki/Variables-and-Functions#function-actions) | N/A

Additional attributes vary depending on the function action specified.

## Child Nodes

None

# Node: Screens

Required: No

This is the root node for defining wizard screens. Generally there will be two Screens elements, one to define screens before commands run, and the second to define screens after commands run.

Individual screen elements will be defined as children of the screens node.

It is possible to have a non-interactive installer with no screens defined, only commands.

## Attributes

Name   | Required? | Description        | Default Value
------ | --------- | ------------------ | --------------
stage  | Yes       | Either "before" or "after" | N/A

## Child Nodes

Screen

# Node: Screen

Required: No

This node defines a single screen. Screens are not sorted by id or title, they appear in the order in which they are defined.

## Attributes

Name     | Required? | Description | Default Value
-------- | --------- | ----------- | -------------
id       | Yes       | Unique identified for the screen. Not displayed, only used for identifying in XML and logging. | N/A
title    | No        | Large text at the top of the screen. | (blank)
subtitle | No        | Smaller text just below the title.   | (blank)

## Child Nodes

Field

# Node: Field

Required: No

Fields are components that make up the body of a screen. Any field that accepts input will save to a variable.

See Field Types below for more details on the different options available for each field type.

## Attributes

Name	| Required?	| Description	| Default Value
------- | ------------- | ------------- | -------------
type    | Yes           | Valid [field type](https://github.com/mambojuice/XWING/wiki/Field-Types) | N/A

Additional attributes apply depending on field type.

## Child Nodes

Option (only for certain field types)

# Node: Commands

Required: No (but what's the point without it?)

This is the root node for commands. Each command will be defined in a command child node.

## Attributes

None

## Child Nodes

Command

# Node: Command

Required: No

Each command node defines an individual command to execute. Commands are not sorted by id or title, they are executed in the order in which they are defined.

## Attributes

Name  | Required?	| Description	| Default Value
----- | ------------- | ------------- | ------------------
id    | yes           | Unique identifier for the command. Not displayed, only used for identifying in XML and logging. | N/A
title | no            | Friendly name of command for displaying the progress. | (blank)
mode  | yes           | Valid [command mode](https://github.com/mambojuice/XWING/wiki/Command-modes) | N/A

Additional attributes apply depending on command mode.

## Child Nodes

Errormsg

## Example:

```xml
<command id="msi_install" mode="execute" path="msiexec.exe" parameters="/qb /i myproduct.msi"/>
```

# Node: Errormsg

Required: No

If a command returns an error (non-zero exit code) a generic error message listing the command ID and exit code value will be displayed. This error message can be overridden by giving the command node an errormsg child. The message contents is the inner text of the errormsg node.

## Attributes

None

## Child Nodes

None

## Example

```xml
<command id="cleanup_windows_temp" mode="execute" path="[[env:comspec]]" parameters="/c del c:\windows\temp\*.* /q/s">
	<errormsg>Unable to delete files from the Windows TEMP folder. Do you have admin permissions?</errormsg>
</command>
```