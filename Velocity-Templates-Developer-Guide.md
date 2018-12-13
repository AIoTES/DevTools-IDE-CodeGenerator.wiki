This guide indicates the basic concepts for the speed template developer, to help the developer to use all the options provided in the tool.
First, the developer must have knowledge of Velocity Template Language, provided in oficial site.


http://velocity.apache.org/engine/1.7/user-guide.html
The template developer has access to the aspects of ontology  under following tags:

*  Variable: to access to a `Map<String,Variable>` of `Variable` given into XML file  must use $variable. The developer has access to XML variables in all moment of the process
Examples:

to get a variable name `$variable.get("varname").getName()`

to get a variable default value `$variable.get("varname").getDefaultValue()`

* All ontologies loaded: Tool access to a `List<OWLOntology>` : $ontologyCompleteList
* Current ontology: To access to current `OWLOntology`: $ontology

*  Classes: to access to a Java `List<OWLClass>` must use $classes

Examples:

to get name of OWLClass `$class.getIRI().getShortForm()`


*  ontology: to access to a list of all ontolgies in the current project
*  classes: to access to a list of class of each ontology into project
*  instances: instances: to access to list of instances of each class into each ontology in project
