The core of this tool is builded totally in Java, giving us a lot of compatibilities and uses for various operating systems. This tool uses maven to manage all dependencies and makes it easy to use for developers who need import the core to their projects. 
To use the core, for example to create your own plugin, the developer must follow a simple steps:

1. First you need no create XmlParser, OntologyLoader, TemplateDataModel and GenerateProject  variables
 * XmlParser class parse the given xml file to TemplateDataModel type
 * OntologyLoader resolve the given ontology path (if is web or local)
 * GenerateProject the main class to process all ontology
 * TemplateDataModel class represent the xml file in Java code

2. Use generateXMLCoordinator method from XmlParser class to get a reference from TemplateDataModel. If some problem occur in the process...the method will return null
3. Add to GenerateProject object the TemplateDataModel
4. Add to GenerateProject object the ontology
5. Add to GenerateProject object the output directory (to store generated files)
6. Add variables to GenerateProject object
7. Use process method to start code generation.


```java
XmlParser parser = new XmlParser();
OntologyLoader ontologyLoader = new OntologyLoader();
GenerateProject genPro = new GenerateProject();
TemplateDataModel model = new TemplateDataMode();
//get instance of TemplateDataModel,giving to method the local file path or URL of the xml location
this.model=this.parser.generateXMLCoordinator("/templates/CodeGenerator/xml/example_file.xml");
//set XML model to generate project 
this.genPro.setMainModel(this.model);
//set the ontology to project and recursive state	
this.genPro.addOntology(this.ontologyLoader.loadOntology("/templates/CodeGenerator/ontology/exampleOntology.owl"), true);
//set output directory
this.genPro.setOutputFolder("target/CodeGeneratorTool/");
//add value to variables
this.genPro.setVariable("targetOperatingSystem","Linux");
this.genPro.setVariable( "cardinality", "2");
this.genPro.setVariable( "templateCount", "2");
this.genPro.setVariable( "ontologyCount", "88");

try{
        genPro.process();
}catch(Exception ex) {
	ex.printStackTrace();
}
```
Test classes

In test classes the user can see various examples of how to use the core of the tool, how handle exceptions and how to provide the needed data to work with ontologies.
In the tests, the user can distinguish how to use Velocity code into XML file, how to read the data to use in core, and in which order it is provided each one of the objects.
The test classes also have a web server to run tests to online templates and ontologies, so this the user can see how to use web providers to template system

Log

You can use [log4j maven dependecy](https://mvnrepository.com/artifact/log4j/log4/1.2.7). With this logging system you can see what is happening in the process background, also you can see all the alerts and errors detected

Errors

The GenerateProject class has a method called getErrors(), this method return an array of all catched exceptions catched amnog the process 
