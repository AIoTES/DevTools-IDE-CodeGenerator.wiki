The XML file has an defined structure, following the next tags:


   XML Structure



- **template-name** (optional):  tag to set the name of template
- **template-version** (optional) :  tag to indicate the version of the template
- **template-description** (optional): tag to add a description 
- **template-author** (optional): has a sub structure to indicate information from author
 - **author-name**: tag to indicate the name of author
 - **author-email**: tag to indicate the e-mail  of author 
 - **author-phone**: tag to indicate author’s phone
- **variables**(optional): indicates if the developer need to add extra variables to the process, the variables tag has a sub-structure:
 - **variable**
   - **name**: indicate variable’s name
   - **default**: indicate the default value of variable
   - **required**: indicate if he variable is required or not 
   - **description**: description to variable
- **macros**: a macro represent an aspect into ontology to process and apply  velocity macro to generate specified code. Macros have a sub-structure too:
  - **macro**
   - **template**: indicate the name of template to apply
   - **for**: indicate the aspect of ontology to process (class, instance,etc)

The XML can contain velocity recognizable code to generate dynamically strings. For example: if the user needs to set dynamically the output file name of each class into output director. For example, user can use into XML to get output file name according  OWLCLassInstance class name: `<output>${OWLCLassInstance.getIRI().getShortForm()}</output>`

Here XML example with correct schema

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Template
		xmlns="http://www.example.org/prueba2" 
		xmlns:x="http://www.w3.org/2001/XMLSchema-instance" 
		x:schemaLocation="http://www.example.org/prueba2 xsd.xsd">
		<template-name>template1</template-name>
		<template-version>1</template-version>
		<template-description>error</template-description>
		<template-author>
			<author-name>Jhon</author-name>
			<author-email>Smith</author-email>	
			<author-phone>123523</author-phone>
		</template-author>
			<variables>
			<variable>
				<name>outputBaseDir</name>
				<default>""</default>
				<required>false</required>
				<description>"variable to set outout base directory"</description>	
			</variable>
		
			<variable>
				<name>cardinality</name>
				<default>0</default>
				<required>false</required>
				<description>"variable to set cardinality"</description>				
			</variable>
			
			<variable>
				<name>templateCount</name>
				<default>0</default>
				<required>false</required>
				<description>"variable to get template count"</description>					
			</variable>
		
			
			<variable>
				<name>ontologyCount</name>
				<default>0</default>
				<required>true</required>
				<description>"variable to set ontology count"</description>					
			</variable>
			

		</variables>
		<macros>
			<macro>
				<template>classes.vm</template>
				<for>class</for>
				<output>classes/${class.getIRI().getShortForm()}</output>
			</macro>
			<macro>
				<template>classes2.vm</template>
				<for>class</for>
				<output>classes2/${ontology.getOntologyID().getOntologyIRI().get().getShortForm().replace(".","")}</output>
				 
			</macro>
			
			<macro>
				<template>propertyValues.vm</template>
				<for>objectProperties</for>
				<output>propertiesValuesOut</output>
				
			</macro>
			 <macro>
				<template>enumerations.vm</template>
				<for>enumeration</for>
				<output>enumerationsDirectory</output>
			</macro>
			<macro>
				<template>instances.vm</template>
				<for>instance</for>
				<output>instancesDirectory</output>
			</macro>
				<macro>
				<template>ontology.vm</template>
				<for>ontology</for>
				<output>ontologyOutput</output>
			 
			</macro>
			
			 
			<macro>
				<template>project.vm</template>
				<for>project</for>
				<output>projectOutput</output>
			</macro>
			  
			<macro>
				<template>subclass.vm</template>
				<for>subclass</for>
				<output>subclassDirectory</output>
			</macro>
			<macro>
				<template>superclass.vm</template>
				<for>superclass</for>
				<output>superclassDirectory</output>
			</macro>			
			
		</macros>
</Template>
```