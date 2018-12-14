**Code Generator Tool**

Creates code from a given ontology using a pluggable template system, depending on which output may be SQL statements, or platform-specific interfaces or any text based files. 
The user just need to provide a XML file to set basic configuration, and set the output directory to generated code.


**Template system**

This tool work with a *template system* composed of xml file/s and velocity macro file/s. Bassically, the tool use the template system provided from the user  and according of XML and velocity files, walk over ontology and generate the code.

The purpose of template system is allow to the user decide which velocity macro apply for each aspect of ontology setting up it in xml file,  can decide the extension for each output file and add extra variables if is needed 

 
**XML file**

XML has a [defined structure](https://gitlab.lst.tfo.upm.es/ebuhid/code.generator/wikis/xml-file-structure), which provides a reliable data structure without ambiguities and semantic errors. The purpose of this is to provide a uniform and structured information recognizable for the complement.The XML file refers to xsd schema who validate the xml document  and provide all components to build consistent XML file. The xsd is builded according all of OWLAPI  provide to access in ontology



**Velocity Templates**  

Are files written following Velocity Template Language (VTL) structure.Te CodeGenerator tool read the velocity templates and replace the VTL code with the content of ontology. [In this guide ](https://gitlab.lst.tfo.upm.es/ebuhid/code.generator/wikis/protege-plugin-guide) the velocity templates developer have the information to access to the content provided by tool to access into each ontology aspects

**Uses**

The code generator tool has a Protege Plugin to be used in Protege Ontology editor and a REST Plugin to use from web services.

 [Protege Plugin guide] (https://gitlab.lst.tfo.upm.es/ebuhid/code.generator/wikis/protege-plugin-guide)
