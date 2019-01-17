To use this tool in Protege,  the user just put the jar file in plugins directory of Protege before run it.
Once Protege start, the user can access to the plugin selecting in Protege menu bar tools>CodeGenerator tool.

![protege-screen1-explain](/uploads/f179bd9a356b1c0eb44447a9299a2601/protege-screen1-explain.jpg)

A- XML source field: This field is to set the location of XML file, user can paste the location of it, or use the button with the three dots to pen file chooser dialog to navidate to the XML file.
If the given path to XML file is correct, and XL file is loaded sucessfully...the location will be stored to be selected if user needs to load it again

B- This table has the variables added into XML file, user can see it name,default value, description and if it is or not required. The column "default value" is editable, allowing the user to modofy the default value for each variable

C- Inthis section user must put the output directory to store generated code...equals in the point "A" the tool stores the path 

D- This option is to select if the tool need to process all imported ontologies recursively together the actual ontology

**Configuring Protege**

After [download](https://protege.stanford.edu/) Protege,the user must put the jar plugin file of CodeGenerator into directory called "plugins" on Protege main directory;
Additionally, the user have to add the following bundles into "bundles" directory (search in the table the bundle link in the row called "files" and download the bundle file):
*  [org.apache.servicemix.bundles.commons-collections-3.2.1_3.jar](https://mvnrepository.com/artifact/org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-collections/3.2.1_3)
*  [org.apache.servicemix.bundles.commons-lang-2.4_6.jar](https://mvnrepository.com/artifact/org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-lang/2.4_6)
*  [jfact-4.0.4.jar](https://mvnrepository.com/artifact/net.sourceforge.owlapi/jfact/4.0.4)
*  [org.apache.servicemix.bundles.jsoup-1.5.2_2.jar](https://mvnrepository.com/artifact/org.apache.servicemix.bundles/org.apache.servicemix.bundles.jsoup/1.5.2_2)
*  [org.apache.servicemix.bundles.velocity-1.7_6.jar](https://mvnrepository.com/artifact/org.apache.servicemix.bundles/org.apache.servicemix.bundles.velocity/1.7_**6)