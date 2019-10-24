The rest service purpose is get to the user the possibility to use the Code Generator tool through a web service.
The REST service receives the input data (Xml coordinator reference, ontology,variables,etc..) via an JSON Object (see below), giving the basic information to the tool to process the ontology. 
The REST service, reads the required information from the JSON and process the ontology, then sends a response referencing a folder which can be displayed in any web browser.

To send the JSON data to REST service, the user needs to do a [POST](https://en.wikipedia.org/wiki/POST_(HTTP)) request to the service (see [Postman](https://www.getpostman.com/) ) to http://localhost:8181/CodeGenerator (replace host and port where appropriate) to start the code generation. After that, the service send a response with a URL which shows the generated code.

## JSON structure

The Json to get into POST request have the following structure:

*  **Template**: The URL to XML coordinator file
*  **ontologies**: The URL to the ontology to be processed, and the boolean value indicating the recursive load
 * *note*: The URL of ontology or xml coordinator can be a path to local file, if the service is running locally.
 * *note*: The user can provide more than one ontology, and more of one variable
*  **variables**: the name-value  of extra variables to add into process  


### Json example

```json
{ 
   template: "http://102.58.2.58/template/complexXml.xml", 
   ontologies:[
     {url:"https://protege.stanford.edu/ontologies/pizza/pizza.owl", recursive:"true"}, 
     {url:"D:/ontologies/Example.owl",recursive:"false"}
   ],
   variables:{"localDate":"1-23-2018", "timeZone":"(GMT+01:00)"} 
}
```

## REST service response

When the process of generate code is finished (may take a while, depending on the template), the service will send a link to user allowing to see the result into web browser. Clicking in given link, the user will see all the generated files on web browser. The output may be downloaded using standard tools such as [wget](https://blog.sleeplessbeastie.eu/2017/02/06/how-to-download-files-recursively/), or others.

## Swagger Open API specification

**Swagger**

swagger.yaml is the OPENAPI specification from this tool. To see how it works, go to [this website](https://editor.swagger.io/?_ga=2.262867658.792161183.1570184470-1127295553.1570184470).

The swagger.yaml file is available in `http://localhost:8181/GenerateCode/swagger`

See [documentation](https://swagger.io/)

## Video tutorial of usage and installation

**Installation**

[![REST Installation](https://img.youtube.com/vi/rS6mhLI09cg/0.jpg)](https://www.youtube.com/watch?v=rS6mhLI09cg&list=PL1oIPhHLHX26SQ14j4_ywcbFBFot2snyh&index=4&t=0s)
 

**Usage**

[![REST usage](https://img.youtube.com/vi/BroCHLL9yhw/0.jpg)](https://www.youtube.com/watch?v=BroCHLL9yhw&list=PL1oIPhHLHX26SQ14j4_ywcbFBFot2snyh&index=5&t=0s)
