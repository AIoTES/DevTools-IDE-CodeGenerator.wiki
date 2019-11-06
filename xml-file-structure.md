The XML file has an defined structure, following the next tags:
- **template-name** (optional):  tag to set the name of template
- **template-version** (optional) :  tag to indicate the version of the template
- **template-description** (optional): tag to add a description of the template
- **variables**(optional): indicates if the user needs to define the value of custom variables in the process, the variables tag has a sub-structure. This tag represent a set of single variables:
   - **variable**: represent a simple variable, with it's attributes below
     - **name**: indicate variable’s name
     - **default**(optional): indicate the default value of variable
     - **required**(optional): indicate if he variable is required or not 
     - **description**(optional): description of variable

- **macros** (obligatory): a macro represent an aspect of the ontology to process and apply velocity macro to generate specified code. Macros tag represents a set of single macros:
     - **macro**: represents a simple macro, with it's attributes below:
     - **template**: indicate the name of the velocity template to apply for this ontology aspect
     - **for**: indicate the aspect of ontology to process. The value is one of: class, NamedIndividual,Ontology,DataProperties,ObjectProperties,Annotations or Project indicating whether the macro is applied for every class, instance, ontology ,DataProperties,ObjectProperties,Annotations respectively.
     - **output**: indicate the name of generated file, relative to the output directory. Velocity language may be used to generate dynamically strings. For example: if the user needs to set dynamically the output file name of each class into output directory. For example, to set output file name according  class name: `<output>${class.getIRI().getShortForm()}</output>`. If the file exists then the output will be appended. If the result is either an empty string, or a directory, the application will be skipped.
     - **imports** (optional): indicate the static classes to be imported as Variables.
       - **FullyQualifiedName**: the class name of the class to be added manually into velocity context. In the context, the static class will be accessible through the class name. For example if the user add the class org.semanticweb.owlapi.model.AxiomType, into velocity template can access to it via $AxiomType 

**Note**

The core of this tool, import by default the following classes:
*  org.semanticweb.owlapi.search.EntitySearcher (static import)
*  org.semanticweb.owlapi.model.AxiomType (static import)
*  org.apache.velocity.tools.generic.EscapeTool.EscapeTool() (a instance of this class)
*  org.semanticweb.owlapi.model.OWLObjectCardinalityRestriction (static import)

So you dont need to add it into the XML coordinator again, if you do it...the tool just replace the default class to the
 given in XML coordinator.
Static import means you can access to all the static methods and variables given in the class, 




 Example of Xml coordinator file with correct schema

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Template
		xmlns="http://www.example.org/exampleTemplate " 
		xmlns:x="http://www.w3.org/2001/XMLSchema-instance" 
		x:schemaLocation="http://www.example.org/exampleTemplate schema.xsd">
		<template-name>XMLExample</template-name>
		<template-version>1.0</template-version>
		<template-description>this template is an example of structure of xml coordinator file</template-description>

		
		<variables>
			<variable>
				<!-- this variable is for put into project a name of package-->
				<name>packageName</name>
				<default></default>
				<!-- if required content is empty or is "false", the program interpret it to false.Otherwise, the program will interpret the containing text (true or false)-->
				<required></required>
				<!-- provide a description to the purpose of this variable, is not obligatory-->
				<description>"variable to setpackage name"</description>					
			</variable>
				
			<variable>
				<name>targetOperatingSystem</name>
				<default>windows</default>
				<required>true</required>
				<description>"variable to set target os"</description>				
			</variable>
		</variables>
		<macros>
			<!--  -->
			<macro>
				<!-- name of velocity template file to apply -->
				<template>classes2.vm</template>
				<!-- name of macro target (for example, this macro is for class and aplly classes.vm to any class of each ontology) -->
				<for>Class</for>
				<!-- this tag tell to the program to create a directory called classes, into this directory will be generated a file who get the name of each class  -->
				<!-- note: in this example the output tag don't provide a extension for resultant files...the user can set it as txt, java, etc( .../${class.getIRI().getShortForm().txt ) -->
				<output>classes/${class.getIRI().getShortForm()}</output>
			</macro>
			<!-- user can create more of one macro for each ontology aspect, and use a different velocity template for each one macro -->
			<macro>
				<template>class.vm</template>
				<for>Class</for>
				<output>classes2/${ontology.getOntologyID().getOntologyIRI()}</output>
			</macro>
			
			<macro>
				<template>Individuals.vm</template>
				<for>NamedIndividual</for>
				<!-- setting extension output as xml -->
				<output>instancesOutputExample.xml</output>
				<imports>
					<FullyQualifiedName>org.semanticweb.owlapi.model.AxiomType</FullyQalifiedName>
				</imports>
			</macro>
			
			<macro>
				<template>Ontology.vm</template>
				<for>ontology</for>
				<output>ontologyOutputExample</output>
			</macro>

			<macro>
				<template>project.vm</template>
				<for>project</for>
				<output>data_props.json</output>
			</macro>
			<macro>
				<template>objectProperties.vm</template>
				<for>ObjectProperties</for>
				<output>obj_props.txt</output>
			</macro>

			<macro>
				<template>dataProperties.vm</template>
				<for>DataProperties</for>
				<output>/props/props.txt</output>
			</macro>
			<macro>
				<template>ontologyAnnotations.vm</template>
				<for>Annotations</for>
				<output>/annotations/annotations.txt</output>
			</macro>
			  			
		</macros>
</Template>
```