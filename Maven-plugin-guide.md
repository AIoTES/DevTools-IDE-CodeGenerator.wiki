The Maven plugin is an adaptation of the core to be used in the Maven lifecycle. It consists of a single goal *generate*, which by default is executed during the *generate-sources* phase; meaning the results could be compiled right after.

# Usage
add the following to your pom.xml:
```xml
...
<build>
    <plugins>
      <plugin>
        <groupId>es.upm.tfo.lst</groupId>
        <artifactId>codegenerator.maven.plugin</artifactId>
        <version>0.0.1-SNAPSHOT</version>
        <executions>
          <execution>
            <id>generate-code</id>
            <goals>
              <goal>generate</goal>
            </goals>
          </execution>
        </executions>
		<configuration>
			<xmlTemplate>file:///myTemplate/template.xml</xmlTemplate>
			<outputDirectory>${project.build.directory}/generated-sources/owl-gen</outputDirectory>
                        <localOntologies>${project.basedir}/src/main/owl/</localOntologies>
			<remoteOntologies> 
				<ontology>https://www.w3.org/ns/sosa/</ontology>
				<ontology>https://www.w3.org/ns/ssn/</ontology>
			</remoteOntologies>
                        <recursiveOntologies>
                                 <ontology>https://www.w3.org/ns/sosa/<ontology>
                        </recursiveOntologies>
			<variables>
				 <varname>varvalue</varname>
                                 <targetOperatingSystem>Linux</targetOperatingSystem>
			</variables>
		</configuration>
      </plugin>
    </plugins>
  </build>
...
```
**NOTE:** Not all elements of the configuration are necesary, only xmlTemplate is necesary, the rest are either optional or have a default value.

## Parameter details

### **&lt;localOntologies>**

Location of the folder containing local ontologies to process. Only files with .owl extension will be processed. If it refers to a single file, it will be processed as given ontology. Ontologies added through this method will be processed as well as any added through CodegenerationMojo.remoteOntologies

*   **Type**: java.io.File
*   **Required**: No
*   **User Property**: local-Ontologies
*   **Default**: ${project.basedir}/src/main/owl/

* * *

### **&lt;outputDirectory>**

Location of the output. It will be added as sources for the compile plugin to use, but it will only compile **.java files.

*   **Type**: java.io.File
*   **Required**: Yes
*   **User Property**: outputDir
*   **Default**: ${project.build.directory}/generated-sources/owl-gen

* * *

### **&lt;recursiveOntologies>**

list of ontologies to process recursively.

*   **Type**: java.util.List
*   **Required**: No
*   **User Property**: recursive-process-for

* * *

### **&lt;remoteOntologies>**

list of URL of ontologies to process. Ontologies added through this method will be proccesed as well as any added through CodegenerationMojo.localOntologies

*   **Type**: java.util.List
*   **Required**: No
*   **User Property**: remote-Ontologies

* * *

### **&lt;variables>**

Variables to add to the Velocity macros.

*   **Type**: java.util.Map
*   **Required**: No
*   **User Property**: variables

* * *

### **&lt;xmlTemplate>**

Location of the XML defining the template system.

*   **Type**: java.net.URL
*   **Required**: Yes
*   **User Property**: template
