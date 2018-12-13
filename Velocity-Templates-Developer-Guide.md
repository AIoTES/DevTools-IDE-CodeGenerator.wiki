This guide indicates the basic concepts for the speed template developer, to help the developer to use all the options provided in the tool.
First, the developer must have knowledge of Velocity Template Language, provided in oficial site.


http://velocity.apache.org/engine/1.7/user-guide.html
The template developer has access to the aspects of ontology  under following tags:

*  Variable: to access to a `Map<String,Variable>` of `Variable` given into XML file  must use $variable. The developer has access to XML variables in all moment of the process
* All ontologies loaded: Tool access to a `List<OWLOntology>` : $ontologyCompleteList
* Current ontology: To access to current `OWLOntology`: $ontology
* Classes: to access to a Java `List<OWLClass>` must use $classes
*  Instances: to access to `Set<OWLNamedIndividual>` of instances of each class into each ontology in project: $instances
* Object Properties:  to  access to `Set< NodeSet<OWLNamedIndividual> >` of  object property values for each class individual : $propertyValues

Examples

to get name of OWLClass `$class.getIRI().getShortForm()`

to get a variable name `$variable.get("varname").getName()`

to get a variable default value `$variable.get("varname").getDefaultValue()`

The process starts in ontologies, entering in each ontology processing each class, and for each class obtain all the instances...that way te tool go obtaining all the elements in ontology.