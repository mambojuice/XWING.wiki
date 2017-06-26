`XWing.exe [Path to XML file]`

XWING will default to logging in the TEMP folder unless otherwise specified in your definition file in the [general](https://github.com/mambojuice/XWING/wiki/Definition-File-Components#node-general) section.

### No parameters

If no parameters are passed, XWing will automatically look for an XML file with the same name as the executable. If an XML file is not found, an error is displayed and XWing will quit.

This makes it easy to bundle XWing as part of a package. If the executable is renamed to "setup.exe" and the XML is saved in the same directory as "setup.xml", users can simply double-click on setup.exe to launch your wizard.

### Path to XML file

If you do not wish to package your XML along with the XWING executable, or if you are launching a definition file from another location, the path can be provided. The full path should be contained in quotes if there are any spaces in the file or folder names.