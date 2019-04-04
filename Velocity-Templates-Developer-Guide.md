This guide indicates the basic concepts for the Velocity template developer, helping the developer use all the options provided in the tool.
First, the developer must have knowledge of [Velocity Template Language](http://velocity.apache.org/engine/1.7/vtl-reference.html), provided in official site.

The process follows the following order (these are the expected values of the foreach component in the XML):
1. project : The templates at project level, those that are runned once.
2. ontology : each ontology, in loading order, will be processed.
3. class : once an ontology is processed all the classes for the given ontology is processed
4. instance : For each ontology all the instances, in the given order. That way the tool walk through all the elements in ontology.
5. object properties: for each instance of each class, the program will process it
6. data properties: for each instance of each class, the program will process it 

[Velocity Template Language (VTL) documentation](http://velocity.apache.org/engine/1.7/user-guide.html) 

The template developer has access to the aspects of ontology following next list.

*variables available in any time of process*
* **$date**: The developer can acces to [Date](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html) class
* **$[variableName]**: The developer has access to XML variables in all moment of the process. To access to a variables given into XML file user must use the $ symbol and the variable name. The variable values are always String.If the developer use `$varname`, velocity will print the variable name. If the developer use `$varname.getValue()` velocity give to the user the value of the variable
* **$[StaticClassName]**: to access to static methods in imports tag. See [Xml file structure](https://gitlab.lst.tfo.upm.es/ebuhid/code.generator/wikis/xml-file-structure)
* **$project** to get the instance of the main class into core. With this reference the developer can access to:
  -  **getOntologies2BProcesed**  Set<*OWLOntology*> of all ontologies to be processed
  -  **getOutputDir** to get the path to output directory

*variables only available in the process order*
* **$ontologyCompleteList**: To access the List<OWLOntology> of all ontologies loaded
  - **$ontology**: To access to current [OWLOntology] (http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLOntology.html) 

  - **$reasoner.getReasoner()** to access a [OWLReasoner](https://owlcs.github.io/owlapi/apidocs_4/org/semanticweb/owlapi/reasoner/OWLReasoner.html)
* **$class**: to acces to [OWLClass](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLClass.html)
* **$instances**: to access to Set<[OWLNamedIndividual](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLNamedIndividual.html)> of instances of each class into each ontology in project
* **$propertyValues**:  to  access to Set< NodeSet<[OWLNamedIndividual](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLNamedIndividual.html)> > of  object property values for each class individual

Not all variables will be available into velocity context at the moment to process the ontologies, for example in project level macros the variables  $ontology, $class or $instance will not be available. But for class level macros both $ontology,$project and $class will be available.The developer need to respect the order for process the velocity macros.
If the user call $class into velocity macro for project...the program will throw an error, but him can access to any ontology loaded

## Examples

to get name of OWLClass `$class.getIRI().getShortForm()`

to get a variable named *varName* use `$varName` or `${varName}`

to get a count of all classes inside an ontology `$ontology.getClassesInSignature().size() `