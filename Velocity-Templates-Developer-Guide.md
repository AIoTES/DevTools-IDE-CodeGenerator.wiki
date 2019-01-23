This guide indicates the basic concepts for the speed template developer, to help the developer to use all the options provided in the tool.
First, the developer must have knowledge of Velocity Template Language, provided in oficial site.
The process starts in ontologies, entering in each ontology processing each class, and for each class obtain all the instances...that way te tool go obtaining all the elements in ontology.

[Velocity Template Language (VTL) documentation](http://velocity.apache.org/engine/1.7/user-guide.html) 

The template developer has access to the aspects of ontology following next list:
* $date: The developer can acces to [Date](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html) class
* $variable: The developer has access to XML variables in all moment of the process. To access to a variables given into XML file user must use the $ symbol and the variable name
* $ontologyCompleteList: To access  to a List<OWLOntology> of all ontologies loaded
* $ontology: To access to current [OWLOntology] (http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLOntology.html) 
* $instances: to access to Set<[OWLNamedIndividual](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLNamedIndividual.html)> of instances of each class into each ontology in project
* $propertyValues:  to  access to Set< NodeSet<[OWLNamedIndividual](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLNamedIndividual.html)> > of  object property values for each class individual
* $class to access to [OWLClass](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLClass.html)
* $reasoner.getReasoner() to access a [OWLReasoner](https://owlcs.github.io/owlapi/apidocs_4/org/semanticweb/owlapi/reasoner/OWLReasoner.html)

**trick**

To get reference to static classes, the user can do the following:

* Declare a variable with empty string content using $Object given from template system
* Declare another variable,use $Object and the package of the needed class to access to it

for example, to acces to AxiomTme user can do:

`#set($Object='')
#set($AxiomType=$Object.class.forName('org.semanticweb.owlapi.model.AxiomType'))
`



Examples

to get name of OWLClass `$class.getIRI().getShortForm()`

to get a variable name use $varName

to get a count of all classes insite an ontology `$ontology.getClassesInSignature().size() `

to use static classes followin te mentiones trick `$ontology.getAxioms($AxiomType.DATA_PROPERTY_ASSERTION)`
