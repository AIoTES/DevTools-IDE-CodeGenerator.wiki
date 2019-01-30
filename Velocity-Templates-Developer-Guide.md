This guide indicates the basic concepts for the Velocity template developer, helping the developer use all the options provided in the tool.
First, the developer must have knowledge of [Velocity Template Language](http://velocity.apache.org/engine/1.7/vtl-reference.html), provided in official site.

The process follows the following order (these are the expected values of the foreach component in the XML):
1. project : The templates at project level, those that are runned once.
2. ontology : each ontology, in loading order, will be processed.
3. class : once an ontology is processed all the classes for the given ontology is processed
4. instance : for each ontology all the instances, in the order given by OWL api, will be processed. 
that way the tool crawls throught all the elements in ontology/ies.  

[Velocity Template Language (VTL) documentation](http://velocity.apache.org/engine/1.7/user-guide.html) 

The template developer has access to the aspects of ontology following next list:
* **$date**: The developer can acces to [Date](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html) class
* **$[variableName]**: The developer has access to XML variables in all moment of the process. To access to a variables given into XML file user must use the $ symbol and the variable name. The variable values are always String.
* **$ontologyCompleteList**: To access the List<OWLOntology> of all ontologies loaded
* **$ontology**: To access to current [OWLOntology] (http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLOntology.html) 
* **$instances**: to access to Set<[OWLNamedIndividual](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLNamedIndividual.html)> of instances of each class into each ontology in project
* **$propertyValues**:  to  access to Set< NodeSet<[OWLNamedIndividual](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLNamedIndividual.html)> > of  object property values for each class individual
* **$class** to access to [OWLClass](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLClass.html)
* **$reasoner.getReasoner()** to access a [OWLReasoner](https://owlcs.github.io/owlapi/apidocs_4/org/semanticweb/owlapi/reasoner/OWLReasoner.html)
* **$instance**
* **$project**

Not all variables will be available, for example for project level macros $ontology, $class nor $instance will be available. But for class level macros both $ontology, and $class will be available.


## Tricks

To get reference to static classes, the user can do the following:

* Declare a variable with empty string content using $Object given from template system
* Declare another variable,use $Object and the package of the needed class to access to it

for example, to acces to AxiomTme user can do:

```
#set($Object='')
#set($AxiomType=$Object.class.forName('org.semanticweb.owlapi.model.AxiomType'))
```

## Examples

to get name of OWLClass `$class.getIRI().getShortForm()`

to get a variable named *varName* use `$varName` or `${varName}`

to get a count of all classes inside an ontology `$ontology.getClassesInSignature().size() `

to use static classes following the mentioned trick `$ontology.getAxioms($AxiomType.DATA_PROPERTY_ASSERTION)`
