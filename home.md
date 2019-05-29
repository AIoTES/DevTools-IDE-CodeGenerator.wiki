**Introductory video**

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/tZQktiUzP8E/0.jpg)](https://www.youtube.com/watch?v=tZQktiUzP8E&list=PL1oIPhHLHX26SQ14j4_ywcbFBFot2snyh&index=2&t=1sE)


**Code Generator Tool**

Creates code from a given ontology using a pluggable template system, depending on which output may be SQL statements, or framework-specific interfaces or any text based file structure. 
The user just needs to provide a XML file reference, a basic configuration, and set the output directory for the generated code.

**Template system**

This tool works with a *template system* composed of an xml file (template coordinator) and velocity macro file/s (code macros). Basically, the tool uses the template system referenced by the user. This template system describes how to process the ontology, and the required additional information for generating the code accordingly.

The purpose of template system is allow to decide which velocity macro apply for each aspect of ontology, defining procedimentaly each output file for the output project.

 
**XML file**

XML has a [defined structure](./xml-file-structure), which provides a reliable data structure without ambiguities and semantic errors. The purpose of this is to provide a uniform and structured information recognizable to the tool. The XML file refers to xsd schema to validate the xml document and provide all components to build consistent XML file. 

The XML File is the template system coordinator, defining any extra variable which needs to be provided by the end user, and how to apply the different macro templates. This application is available as described in OWLAPI access to ontologies, i.e: the whole ontology, each class, each enumeration, each instance, each property; additionally a project application is defined, which is just applied once every generation process.

**Velocity Templates**  

Are files written following [Velocity Template Language (VTL)](http://velocity.apache.org/engine/1.7/vtl-reference.html) structure. The CodeGenerator tool reads the velocity templates and replace the VTL code with the content of ontology. [In this guide ](./Velocity-Templates-Developer-Guide) the velocity templates developer have the information to access to the content provided by tool to access into each ontology aspects

**Uses**

The code generator tool has a [Protege Plugin](./protege-plugin-guide) to be used in Protege Ontology editor, a [Maven plugin](./Maven-plugin-guide), and a [REST service](./REST-plugin-guide) to use as a set of web services.
