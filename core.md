The core of this tool is builded totally in Java, giving us a lot of compatibilities and uses for various operating systems. This tool uses maven to manage all dependencies and make more easy use for developers wich need import the core to his projects. 
The main class of this tool is called "GenerateCode"  who is in charge to generate code from given template sistem, so any project which import this core as a dependency, must call this class as a main class to generate codeTto make the core work, the developer must follow a simple steps to grant all needed data to process the ontology.

In the core exists a class who is in charge to parse the XML file to java code, called XmlParser. The XmlParser class  need a reference to XML file (could be a string representing a file stored in filesystem or a URL referencing a online tempalte ),internalli the core can chech the source of the given XML path and decide if is an url o a local file.



