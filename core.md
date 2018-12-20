The core of this tool is builded totally in Java, giving us a lot of compatibilities and uses for various operating systems. This tool uses maven to manage all dependencies and make more easy use for developers wich need import the core to his projects. 
The main class of this tool is called "GenerateCode"  who is in charge to generate code from given template sistem, so any project which import this core as a dependency, must call this class as a main class to generate codeTto make the core work, the developer must follow a simple steps to grant all needed data to process the ontology.

The following code explains how developer will use this dependency:

`XmlParser parser = new XmlParser();
		
		OntologyLoader	ontologyLoader = new OntologyLoader();
		this.parser.generateXMLCoordinator(this.templateBasePath+"complexXml.xml");
		this.model = this.parser.getXmlCoordinatorDataModel();
		this.genPro = new GenerateProject();
		//set XML model to generate project 
		this.genPro.setMainModel(this.model);
		//set the ontology to project and recursive state
		this.genPro.addOntology(this.ontologyLoader.loadOntology(this.ontologyBasePath+"universidad.owl"), true);
		//set diectory path to load all template needed files
		this.genPro.setLocalBaseLoaderPath(parser.getTemplateBasePath().getPath());
		//System.out.println("base loader path "+parser.getTemplateBasePath());
		//set output directory
		this.genPro.setOutputFolder("target/completeTest/");`