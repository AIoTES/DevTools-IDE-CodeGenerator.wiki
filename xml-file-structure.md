The XML file has an defined structure, following the next tags:


   XML Structure



- **template-name** (optional):  tag to set the name of template
- **template-version** (optional) :  tag to indicate the version of the template
- **template-description** (optional): tag to add a description 
- **template-author** (optional): has a sub structure to indicate information from author
 - **author-name**: tag to indicate the name of author
 - **author-email**: tag to indicate the e-mail  of author 
 - **author-phone**: tag to indicate author’s phone
- **variables**(optional): indicates if the developer need to add extra variables to the process, the variables tag has a sub-structure. This tag represent a set of single variables:
   -**variable**: represent a simple variable, with it's atributes below
     - **name**: indicate variable’s name
     - **default**: indicate the default value of variable
     - **required**: indicate if he variable is required or not 
     - **description**: description to variable

- **macros** (obligatory): a macro represent an aspect into ontology to process and apply  velocity macro to generate specified code. Macros tag represents a set of single macros:
     - **macro**: represents a simple macro, with it's atributes below:
     - **template**: indicate the name of template to apply
     - **for**: indicate the aspect of ontology to process (class, instance,etc)
     - **output**: indicate the name of generated file
     - **imports**: indicate the static classes to be imported
       - **package**: the package to class to be added manually into velocity context


Note: The import tag is not obligatory and the user can add or not imports into each macro. In the context, the static class will be accessible through the class name. For example if the user add the class org.semanticweb.owlapi.model.AxiomType, into velocity template can acess to it via $AxiomType 

The XML can contain velocity recognizable code to generate dynamically strings. For example: if the user needs to set dynamically the output file name of each class into output director. For example, user can use into XML to get output file name according  OWLCLassInstance class name: `<output>${OWLCLassInstance.getIRI().getShortForm()}</output>`

**Obligatory and nor obligatory tags**

Some tags into XML are not obligatory, like author or variables. This means if the user dont need to add some extra variables or the author information is not necessary.
The macro tags is obligatory, becose it dont have sense to use a xml coordinator file without any macro to apply

The following tags are obligatory

* <macros> and all of its subtags (macro,template, for,output)   
* all the tags of XML which defines the xml structure, like the schemalocation, version and root tag 
 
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
				<template>classes.vm</template>
				<!-- name of macro target (for example, this macro is for class and aplly classes.vm to any class of each ontology) -->
				<for>class</for>
				<!-- this tag tell to the program to create a directory called classes, into this directory will be generated a file who get the name of each class  -->
				<!-- note: in this example the output tag don't provide a extension for resultant files...the user can set it as txt, java, etc( .../${class.getIRI().getShortForm().txt ) -->
				<output>classes/${class.getIRI().getShortForm()}</output>
			</macro>
			<!-- user can create more of one macro for each ontology aspect, and use a different velocity template for each one macro -->
			<macro>
				<template>classes2.vm</template>
				<for>class</for>
				<output>classes2/${ontology.getOntologyID().getOntologyIRI()}</output>
				 
			</macro>
			
			<macro>
				<template>propertyValues.vm</template>
				<for>objectProperties</for>
				<!-- setting extension output as txt -->
				<output>propertyValuesOutputExample.txt</output>
				
			</macro>
			
			 <macro>
				<template>enumerations.vm</template>
				<for>enumeration</for>
				<!-- setting extension output as java -->
				<output>enumerationsOutputExample.java</output>
			</macro>
			
			<macro>
				<template>instances.vm</template>
				<for>instance</for>
				<!-- setting extension output as xml -->
				<output>instancesOutputExample.xml</output>
                                <imports>
                                   <package>org.semanticweb.owlapi.model.AxiomType</package>
                                </imports>
			</macro>
			
			<macro>
				<template>ontology.vm</template>
				<for>ontology</for>
				<output>ontologyOutputExample</output>
			</macro>

			<macro>
				<template>project.vm</template>
				<for>project</for>
				<output>projectOutputExample</output>
			</macro>
			  			
		</macros>
</Template>
```