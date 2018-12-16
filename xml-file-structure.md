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
[simple.xml](/uploads/b3a907cfd64b679262f1412c3ba38dd2/simple.xml)