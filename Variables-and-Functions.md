# Environment Variables

Environment variables can be accessed by adding the "env:" prefix to your variable reference.

For example, to delete all items in the temp folder here is what a command may look like:

```xml
<command id="clean_temp" mode="execute" path="[[env:comspec]]" arguments="/c del [[env:temp]]\*.* /q/s"/>
```

# Function Actions

## builtin

## command_output

Command_output will capture the output of an external command and return the results.

IMPORTANT: Commands are executed as they are referenced, so it is possible to have a function return different values throughout your wizard. This may or may not be your intent!

Additional attributes for command_output:

Name	Required?	Description	Default Value
path	Yes	Path to the command to execute	N/A
TBD			

## file_read

File_read will read a plaintext file and return the results.

Additional attributes for file_read:

Name	| Required?      | Description | Default Value
------- | -------------- | ----------- | --------------
path    | Yes            | Path to the file to read | N/A

## reg_read

Reg_read will read the value of a registry key and return the results.

**_NOT YET IMPLEMENTED IN CODE_**

## math

Math will evaluate a mathematical function and return the result.

The expression should be contained within the inner text of the node.

## strip_extra_space

Strip_extra_space will return the string it is passed, minus any leading and trailing spaces.

The expression should be contained within the inner text of the node.

## xml_value

XML_value will return an XML value from file and a given XPATH.

**_NOT YET IMPLEMENTED IN CODE_**