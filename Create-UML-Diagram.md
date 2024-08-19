How to create the UML Diagram for the code using
- [PlantUML](https://plantuml.com/en/)
- [PlantUmlClassDiagramGenerator](https://github.com/pierre3/PlantUmlClassDiagramGenerator)

# Prerequisites
You need installed:
- java, GraphViz and PlantUML. (See PlantUML for details)
- .Net 8.0 SDK

## Installation of PlantUmlClassDiagramGenerator
Install PlantUmlClassDiagramGenerator via the command:
```sh
dotnet tool install --global PlantUmlClassDiagramGenerator
```

You can also install the VSCode extension additionally. I don't know if it is required. I just did

# How To Run
1. Open command line or powershell and run
```sh
puml-gen <PATH_TO_MAGIC_APPRENTICE> <PATH_TO_OUTPUT> -dir -excludePaths tests,.godot,addons -createAssociation
```
<PATH_TO_OUTPUT> should be idealy empty.
### Explanation Of Command
- puml-gen calls the tool PlantUmlClassDiagramGenerator 
- <PATH_TO_MAGIC_APPRENTICE> has to be the absolute path to the code
- <PATH_TO_OUTPUT> has to be the absolute path to the folder where the .puml files should end up
- -dir means that the paths are folders
- -excludePaths tests,.godot,addons will exclude the files from these folders, since in these folders is no code for the project but other stuff. The folder paths have to be relative to <PATH_TO_MAGIC_APPRENTICE>
- -createAssociation Creates object associations from the fields and properties. i.e. makes it so that the UML diagram shows that associations of classes

2. put the plantuml.jar file next to the now created include.puml file inside <PATH_TO_OUTPUT> and open cmd or powershell and run
```sh
java -jar .\plantuml.jar -tsvg .\include.puml
```
Makes sure to use the correct name of your plantuml.jar.   
The -tsvg will create a svg instead of png. This is neccassary since our class diagram is to large for png

You now have a include.svg that contains a UML class diagram of the C# code.  
Sadly this does not include the logic from scene files. So components are not linked :(