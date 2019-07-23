Once installed, and Protege has started, the user can access to the plugin selecting in Protege menu bar tools>CodeGenerator tool.

![PluginScreenshot](uploads/a1eebc72b8f60cc226b15edeaf8fb984/PluginScreenshot.jpg)

A- XML source field: This field is to set the location of XML file, user can paste the location of it, or use the button with the three dots to pen file chooser dialog to navidage to select a local XML file.
If the given path to XML file is correct, and XLM file is loaded sucessfully; the location will be stored to be selected if user needs to load it again.

B- This table has the variables added into XML file, user can see it name, (default) value, description and whether it is or not required. The column "value" is editable, allowing the user to modify the value for each variable

C- In this section user must put the output directory to store generated code. As in the point "A" the tool stores the path for later use, and can use the button to select a local folder. 

D- This option is to select if the tool need to process all imported ontologies recursively together the actual ontology, if not selected only the actual ontology (and its classes, instanes, etc) will be processed.

E- Button to show the Template description given into XML file

## Installation

After [downloading](https://protege.stanford.edu/) Protege,the user must put the jar plugin file of CodeGenerator into directory called "plugins" on Protege main directory.
Additionally, the user have to add the following bundles into "bundles" directory (search in the table the bundle link in the row called "files" and download the bundle file):
*  [org.apache.servicemix.bundles.commons-collections-3.2.1_3.jar](https://mvnrepository.com/artifact/org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-collections/3.2.1_3)
*  [org.apache.servicemix.bundles.commons-lang-2.4_6.jar](https://mvnrepository.com/artifact/org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-lang/2.4_6)
*  [jfact-4.0.4.jar](https://mvnrepository.com/artifact/net.sourceforge.owlapi/jfact/4.0.4)
*  [jsoup-1.11.3](https://mvnrepository.com/artifact/org.jsoup/jsoup/1.11.3) (download jar file)
*  [org.apache.servicemix.bundles.velocity-1.7_6.jar](https://mvnrepository.com/artifact/org.apache.servicemix.bundles/org.apache.servicemix.bundles.velocity/1.7_6)
*  [velocity-tools](https://mvnrepository.com/artifact/org.apache.servicemix.bundles/org.apache.servicemix.bundles.velocity-tools/2.0_1)
## Video explanation

[![ProtegePlugin example video](https://img.youtube.com/vi/lhb9xGS0FRI/0.jpg)](https://www.youtube.com/watch?v=lhb9xGS0FRI&list=PL1oIPhHLHX26SQ14j4_ywcbFBFot2snyh&index=3&t=0s)