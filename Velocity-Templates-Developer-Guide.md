This guide indicates the basic concepts for the speed template developer, to help the developer to use all the options provided in the tool.
First, the developer must have knowledge of Velocity Template Language, provided in oficial site

http://velocity.apache.org/engine/1.7/user-guide.html
The template developer has access to the aspects of ontology  under following tags:
*  variable in XML: to access to a `Map<String,Variable>` of `Variable` given into XML file  must use $variable

to get a variable name `$variable.get("varname").getName()`

to get a variable value `$variable.get("varname").getDefaultValue()`

*  variables: to access to a Java `List<OWLClass>` must use $variables


*  ontology: to access to a list of all ontolgies in the current project
*  classes: to access to a list of class of each ontology into project
*  instances: instances: to access to list of instances of each class into each ontology in project
