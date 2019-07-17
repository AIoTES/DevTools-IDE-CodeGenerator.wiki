This guide indicates the basic concepts for the Velocity template developer, helping the developer use all the options provided in the tool.
First, the developer must have knowledge of [Velocity Template Language](http://velocity.apache.org/engine/1.7/vtl-reference.html), provided in official site.

The process follows the following order (these are the expected values of the "for" tag in the XML):
1. **Project**: The templates at project level, those that are runned once.
2. **Ontology**: each ontology, in loading order, will be processed.
3. **Annotations**: All annotations for each ontology,in loading order, will be processed.
4. **Class**: once an ontology is processed all the classes for the given ontology is processed
5. **NamedIndividual**: For each ontology all the instances, in the given order. That way the tool walk through all the elements in ontology.
6. **ObjectProperties**: for each instance of each class, the program will process it
7. **DataProperties**: for each instance of each class, the program will process it 

note: inside XML file, the mentioned tags can be putted in any order, but the tool  process it in following this order

[Velocity Template Language (VTL) documentation](http://velocity.apache.org/engine/1.7/user-guide.html) 

The template developer has access to the aspects of ontology following next list.

*variables available in any time of process*
* **$date**: The developer can acces to [Date](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html) class
* **$[variableName]**: The developer has access to XML variables in all moment of the process. To access to a variables given into XML file user must use the $ symbol and the variable name. The variable values are always String.If the developer use `$varname`, velocity will print the variable name. If the developer use `$varname.getValue()` velocity give to the user the value of the variable
* **$[StaticClassName]**: to access to static methods in imports tag. See [Xml file structure](https://gitlab.lst.tfo.upm.es/ebuhid/code.generator/wikis/xml-file-structure)
* **$project** to get the instance of the main class into core. With this reference the developer can access to:
  -  **$project.getOntologies2BProcesed()**  Set<*OWLOntology*> of all ontologies to be processed
  -  **$project.getOutputDir()** to get the output path
  -  **$project.getTemplateName()** to get the template name
  -  **$project.getTemplateVersion()** to get the template version
  -  **$project.getTemplateAuthor()** to get the template author 
  -  **$project.getTemplateDescription()** to get the template description 

*variables only available in the process order*

  - **$reasoner.getReasoner()** to access a [OWLReasoner](https://owlcs.github.io/owlapi/apidocs_4/org/semanticweb/owlapi/reasoner/OWLReasoner.html)
* **$class**: to acces to [OWLClass](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLClass.html)

* **$NamedIndividual**: to acces to [OWLDifferentIndividualsAxiom](http://owlcs.github.io/owlapi/apidocs_5/org/semanticweb/owlapi/model/OWLDifferentIndividualsAxiom.html) representing a instance of actual class. This is only available when the core process Named Individual,Data Properties and Object Properties

Not all variables will be available into velocity context at the moment to process the ontologies, for example in project level macros the variables  $ontology, $class or $instance will not be available. But for class level macros both $ontology,$project and $class will be available.The developer need to respect the order for process the velocity macros.
If the user call $class into velocity macro for project...the program will throw an error,but can access to any ontology loaded and get the class through ontology using OWL API

## Examples

to get name of OWLClass `$class.getIRI().getShortForm()`

to get a variable named *varName* use `$varName` or `${varName}`

to get a count of all classes inside an ontology `$ontology.getClassesInSignature().size() `

## Video Tutorial

### Quick review of Velocity Template Languaje
[![Quick review of Velocity Template Languaje](https://img.youtube.com/vi/A7DAW8wgotE/0.jpg)](https://www.youtube.com/watch?v=A7DAW8wgotE) 

Here is the  [Link](https://git.activageproject.eu/Example_Code/codegenerator.template.html) to java project used in the video

### Quick review of OWL API
[![Quick review of OWL API](https://img.youtube.com/vi/fygIRkPTrKU/0.jpg)](https://www.youtube.com/watch?v=fygIRkPTrKU) 

### Creating Codegenerator Templates
[![Creating Codegenerator Templates](https://img.youtube.com/vi/3ohyXz2hGOQ/0.jpg)](https://www.youtube.com/watch?v=3ohyXz2hGOQ)


