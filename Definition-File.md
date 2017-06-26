There are four major components (XML nodes) to any definition file:

* General
* Screens ("before" stage)
* Commands
* Screens ("after" stage)

All nodes are encapsulated within the master "wizard" node.

The definition file is processed in the following stages:

1. Load information defined in the "general" node
2. Display screens defined in the "before" stage
3. Execute commands
4. Display screens defined in the "after" stage

# Examples

Here's an example of a very minimal definition file:

```xml
<wizard>
	<general title="My first definition file"/>
	<screens stage="before">
		<screen id="first" title="Screen 1" subtitle="This is the first screen">
			<field type="label" text="Welcome to my simple wizard!"/>
			<field type="label" text="Please click Next to continue..."/>
		</screen>
	</screens>

	<commands>
		<command id="batch_test" title="Executing batch file" mode="execute" path="pingtest.cmd"/>
	</commands>

	<screens stage="after">
		<screen id="last" title="Done!">
			<field type="label" text="Who's awesome? You're awesome!"/>
		</screen>
	</screens>
</wizard>
```

And here's a more advanced example:

```xml
<wizard>
	<general title="[[title]]" width="640" height="480" log="XWING_advanced.log" />

	<variables>
		<var name="field1" value="Type something here!"/>
		<var name="field2"/>
		<var name="field3"/>
		<var name="field4"/>
		<var name="title" value="Advanced XWING Definition File Example"/>
	</variables>

	<functions>
		<func name="math_test" action="math">4 + 3</func>
		<func name="bool_test_1" action="bool">1 = 2</func>
		<func name="bool_test_2" action="bool">"foo" = "foo"</func>
		<func name="c_contents" action="command_output" path="[[env:comspec]]" arguments="/c dir c:\" />
	</functions>

	<screens stage="before">
		<screen id="command_test" title="Contents of C:\">
			<field type="label" text="{{c_contents}}"/>
		</screen>
		<screen id="first" title="Screen 1" subtitle="This is the first screen">
			<field type="label" text="Hey dude, fill in these fields"/>
			<field type="input" label="Input Field" var="field1"/>
			<field type="input" label="Another Field" var="field2"/>
		</screen>
		<screen id="second" title="Screen 2" subtitle="This is the second screen">
			<field type="label" text="Here is an example of some other field types:"/>
			<field type="dropdown" label="Dropdown test" var="field3">
				<option>Value 1</option>
				<option>Value 2</option>
			</field>
			<field type="radio" label="Radio test" var="field4">
				<option>Option 1</option>
				<option>Option 2</option>
			</field>
		</screen>
	</screens>

	<commands>
		<command id="save_xml" title="Save installer info" mode="save" path="C:\XWING_test.xml"/>
		<command id="cleanup_temp" title="Cleanup temp folder" mode="execute" path="[[env:comspec]]" parameters="/c del /q/s [[env:temp]]"/>
		<command id="batch_test" title="Executing batch file" mode="execute" path="pingtest.cmd"/>
		<command id="errormsg_test" title="Delete a file" mode="execute" path="[[env:comspec]]" parameters="/c exit 1">
			<errormsg>Unable to find the file to delete! You should try again</errormsg>
		</command>
		<command id="ping2" title="Ping test 2" mode="execute" path="[[env:comspec]]" parameters="/c ping localhost"/>
	</commands>

	<screens stage="after">
		<screen id="last" title="Done!">
			<field type="label" text="Who's awesome? You're awesome!"/>
		</screen>
	</screens>
</wizard>
```