To use this tool in Protege,  the user just put the jar file in plugins directory of Protege before run it.
Once Protege start, the user can access to the plugin selecting in Protege menu bar tools>CodeGenerator tool.

![protege-screen1-explain](/uploads/d6441d93076afd50f44b558deb13a7fb/protege-screen1-explain.jpg)

A- XML source field: This field is to set the location of XML file, user can paste the location of it, or use the button with the three dots to pen file chooser dialog to navidate to the XML file.
If the given path to XML file is correct, and XL file is loaded sucessfully...the location will be stored to be selected if user needs to load it again

B- This table has the variables added into XML file, user can see it name,default value, description and if it is or not required. The column "default value" is editable, allowing the user to modofy the default value for each variable

C- Inthis section user must put the output directory to store generated code...equals in the point "A" the tool stores the path 

D- This option is to select if the tool need to process all imported ontologies recursively together the actual ontology


After load the XML file, the tool loads automatically a table showing to user athe list of variables loaded in xml and  details  of all variables (description, default value, name and if it is required or not). The default value section of each variable is editable, user just need to perform a doble-click into default value field  to edit it.

In the bottom, the user need to select the output directory to save generated code. The plugin show an alert if some data isn't loaded (like XML file, or output directory) or any problem has occur
