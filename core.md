The core of this tool is builded totally in Java, giving us a lot of compatibilities and uses for various operating systems. This tool uses maven to manage all dependencies and make more easy use for developers wich need import the core to his projects. 
To use the core, the developer must follow a simple steps:


```
XmlParser parser = new XmlParser();
OntologyLoader ontologyLoader = new OntologyLoader();
GenerateProject genPro = new GenerateProject();
//get instance of TemplateDataModel,giving to method the local file path or URL of the xml location
this.model=this.parser.generateXMLCoordinator(this.templateBasePath+"complexXml.xml");
//set XML model to generate project 
this.genPro.setMainModel(this.model);
//set the ontology to project and recursive state	this.genPro.addOntology(this.ontologyLoader.loadOntology(this.ontologyBasePath+"universidad.owl"), true);
//set output directory
this.genPro.setOutputFolder("target/completeTest/");
//add value to variables
this.genPro.setVariable("targetOperatingSystem","Linux");
this.genPro.setVariable( "cardinality", "2");
this.genPro.setVariable( "templateCount", "2");
this.genPro.setVariable( "ontologyCount", "88")
genPro.process();
```