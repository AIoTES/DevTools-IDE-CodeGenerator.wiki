# REST User Interface
The REST variant of the Code Generator tool also has a simple and useful web interface to make the process of configuring and generating code with the tool much easier

## Usage
After deploy the CodeGenerator REST variant (see [REST tutorial](https://gitlab.lst.tfo.upm.es/Activage-madrid-ds/code.generator/wikis/REST-plugin-guide)), to access to UI the user must go to  **http://localhost:8181/GenerateCode/ui**

![ui-screenshot](uploads/3e52002eeb3d72bb15087c2f503ed45d/ui-screenshot.jpg)

*  XmlCoordinator path: Field to add XML coordinator's url
*  Ontologies: In the field the user mut put the URL of ontology to be loaded in the process. Checking the checkbox, indicates if this ontology will be or not loaded recursively. After press add button, the user see the added ontology in the table placed in the left
*  varaibles: Like in the top mentioned point, here the user can add some extra variables, and pressing the add button will fill the table showing in it the variable added

finnaly, pressing Generate Code button, the plugin will start to generate the code following the given configuration