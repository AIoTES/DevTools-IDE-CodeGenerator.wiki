The rest service purpose is get to the user the possibility to use the Code Generator tool through a web service.
The REST service receive the input  data (Xml coordinator, ontology,variables,etc..) via an Json Object, giving the basic information to the tool to process the ontology. 
The REST service, read the information stored into Json and process the ontology, and send a response displaying into web browser  the result of the process.

To send the Json data to REST service, the user needs to do a [POST](https://en.wikipedia.org/wiki/POST_(HTTP)) request to the service (see [Postman](https://www.getpostman.com/) ) to http://localhost:8181/CodeGenerator to start the code generation. After that, the service send a response with a URL  wich show the generated code according with  the given Json

**Json structure**

The Json to get into POST request have the following structure:

*  Template: The URL to XML coordinator file
*  ontologies: The URL to the ontology to be processed, and the boolean value indicating the recursive load
*  variables: the name-value  of extra variables to add into process  

*note*: The URL of ontology or xml coordinator can be a path to local file

*note*: The user can provide more of one ontology into the json, and more of one variable

**Json example**

`{ template: "http://localhost/template/complexXml.xml", ontologies:[{url:"https://protege.stanford.edu/ontologies/pizza/pizza.owl", recursive:"true"},{url:"D:/ontologies/Example.owl",recursive:"false"}], variables:{"localDate":"1-23-2018", "timeZone":"(GMT+01:00)"} }`

**REST service response**

When the process of generate code is finish, the service will send a link to user allowing to see the result into web browser. Clicking in given link, the user will see all the generated files on web browser




