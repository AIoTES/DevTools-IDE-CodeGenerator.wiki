This guide indicates the basic concepts for the speed template developer, to help the developer to use all the options provided in the tool.
First, the developer must have knowledge of Velocity Template Language, provided in oficial site.
The process starts in ontologies, entering in each ontology processing each class, and for each class obtain all the instances...that way te tool go obtaining all the elements in ontology.

[Velocity Template Language (VTL) documentation](http://velocity.apache.org/engine/1.7/user-guide.html) 

The template developer has access to the aspects of ontology following next list:

* $variable: The developer has access to XML variables in all moment of the process. To access to a variables given into XML file user must use the $ symbol and the variable name
* $ontologyCompleteList: To access  to a List<OWLOntology> of all ontologies loaded
* $ontology: To access to current [OWLOntology] (http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLOntology.html) 
* $instances: to access to Set<[OWLNamedIndividual](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLNamedIndividual.html)> of instances of each class into each ontology in project
* $propertyValues:  to  access to Set< NodeSet<[OWLNamedIndividual](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLNamedIndividual.html)> > of  object property values for each class individual
* $class to access to [OWLClass](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLClass.html)

Examples

to get name of OWLClass `$class.getIRI().getShortForm()`

to get a variable name `$variableName.getName()`, and get the value of it `$variableName.getDefaultValue()`

to get a count of all classes insite an ontology `$ontology.getClassesInSignature().size() `

