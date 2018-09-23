Dependinator visualizes code structure and dependencies in a map-like interface to make it easier to understand and refactor the architecture. For an overview, see the [main page](https://github.com/michael-reichenauer/Dependinator) 
## Table of Contents
- [Start](#start)
  * [How to start using Dependinator](#how-to-start-using-dependinator)
  * [How to tryout using the included example model](#how-to-tryout-using-the-included-example-model)
  * [How to show recently used models](#how-to-show-recently-used-models)
- [Use the model view](#use-the-model-view)
  * [How to customize the model layout](#how-to-customize-the-model-layout)
  * [How to use the node toolbar buttons](#how-to-use-the-node-toolbar-buttons)
  * [How to update the model view](#how-to-update-the-model-view)
  * [How to hide/suppress nodes and dependencies](#how-to-hide-suppress-nodes-and-dependencies)
  * [How to show hidden nodes](#how-to-show-hidden-nodes)
  * [How to search and go to a node](#how-to-search-and-go-to-a-node)
  * [How to enable node code comments](#how-to-enable-node-code-comments)
  * [How to enable namespace node descriptions](#how-to-enable-namespace-node-descriptions)
- [Dependency Explorer](#dependency-explorer)
  * [How to start Dependency Explorer](#how-to-start-dependency-explorer)
  * [Switch dependency sides](#switch-dependency-sides)
  * [How to use use the items toolbar buttons](#how-to-use-use-the-items-toolbar-buttons)
  * [Suppress/hide dependencies](#suppress-hide-dependencies)
  * [How suppressed/hidden dependencies](#how-suppressed-hidden-dependencies)
- [Show Source Code](#show-source-code)
  * [How to show the source code](#how-to-show-the-source-code)
  * [How to show the source in Visual Studio](#how-to-show-the-source-in-visual-studio)
  * [How to open Dependinator from within Visual Studio](#how-to-open-dependinator-from-within-visual-studio)
- [Misc](#misc)
  * [How to show a Go language code model](#how-to-show-a-go-language-code-model)
  * [How to update Dependinator](#how-to-update-dependinator)
  * [How to save the model](#how-to-save-the-model)
  * [How to solve merge conflicts](#how-to-solve-merge-conflicts)

## Start 
### How to start using Dependinator
Install he [latest release](https://github.com/michael-reichenauer/Dependinator/releases/latest) and start the application. Click on the "Open File" link and select a .Net exe or dll file or a Visual Studion .sln file. Dependinator will parse the assemblies and show the structure of the code, with lines representing references/dependencies.

### How to tryout using the included example model
I you just want to tryout Dependinator, there is an "Open example model" link in the open model view, which will open the included example model (of the Dependinator.exe). 

### How to show recently used models
Just start Dependinator and the most recently used models will be listed on in the left column. But it is even more convenient to pin Dependinator to the task bar and right click the icon to access the recent list there. 

## Use the model view 
### How to customize the model layout
You can move and resize nodes to customize the layout of model, e.g. to better reflect the intention of the design. Lines can be "bent" to avoid crossing nodes.
 
* Click on a node and drag it
* Click a line and drag the line
* Click on the node and use the node toolbar buttons for more layout options.

### How to use the node toolbar buttons
Clicking on a node will show a toolbar with some useful buttons. These are:
[[images/node_toolbar.png]]

* Increase node size. Often used to make an important node mor visible
* Decrease node size, used to make a node less visible
* Show Dependency Explorer, used to explore references to and from that node and its sub nodes.
* Show source, for types and members, the source code can be shown.

### How to update the model view
Dependinator automatically monitors the source data (.net assemblies, .json) for modifications, e.g. after an compilation. Once a modification id detected, the model is updated to reflect the changes within a few seconds. You can also click on the F5 key, but that is usually not needed.

### How to hide/suppress nodes and dependencies
A project often has code that is necessary, but very interesting from a dependency view point. E.g. utility functions. These might be references from al over the system and would make the model unnecessary complex. These nodes can be hidden/dimmed by use the nodes menu toolbar button and select "Hide ...". The node will be grayed and and all references to the nodes and its children will be hidden as well.

### How to show hidden nodes
Nodes (and dependencies) that have been hidden can be shown by either select the hidden node and use the nodes menu toolbar button and select "Show ..." or select the node in the main window menu toolbar button in the "Show hidden ..." sub-meny.
  
### How to search and go to a node
Type parts of the node name in the search field up on the right. Then select one of the alternatives and the view will pan and zoom until that node is shown. The search box also supports "Camel Case Search". E.g. Searching for "NoVM" might list names that contains text like "NodeViewModel" and "NotesViewManager".

### How to enable node code comments
For type and member nodes, the corresponding code comment ("/// comments ...") is shown in the model, if the XML documentation file for the assembly is found while parsing the assembly. To ensure that the compiler generates this XML file, open the project properties | Build page and check the "XML documentation file" checkbox and make sure that the XML file has the same name as the assembly file. 

### How to enable namespace node descriptions
.NET does not support specifying a "/// comments ..." for namespaces. However, if there is a empty class type in that name space named "NamespaceDoc" with a "///" comment, the model will show that comment for the namespace node.

## Dependency Explorer
The model view shows dependencies between two nodes (and their sub nodes) as one line. The Dependency Explorer (DI) window can be used to investigate these dependencies in more detail.

### How to start Dependency Explorer
The Dependency Explorer can be started by clicking on a node and then click on the "Show Dependency Explorer..." toolbar button. This will show dependencies for that node (and its sub nodes). To explore dependencies for just one line between nodes, you can right click on the line and select "Show ..."  

### Switch dependency sides
The explorer will show dependencies from one side to the other, but you can switch sides by either clicking on the "Switch Sides" tool bar button in the title bar, or by clicking o the big arrow in the description row below.
  
### How to use use the items toolbar buttons
Hovering over an item in the explorer, will show a few toolbar buttons for that item, they are:
* Toggle expand/collapse all sub items
* Show source, which for types and members, will show the source code for that node
* Show Dependency Explorer, which will show another explorer window based on that node 
* Suppress dependencies, which will hide that node and its dependencies. 

### Suppress/hide dependencies
While using the Dependency Explorer, one often want to concentrate on a specific area. To temporary suppress/hide dependencies in the current window, click on the items "Suppress dependencies" toolbar button. If used on the left side, it will hide dependencies from that node and if used on the right side, dependencies to that node will be hidden. 

### How suppressed/hidden dependencies
To show hidden nodes and their dependencies, use the windows title toolbar button "Show suppressed..." to show the node again.

## Show Source Code
For types and members it is possible to see the source code. Often, the actual source file can be shown and in some cases, Dependinator will show the decompiled code. 
 
### How to show the source code
Click on a node and then click on the "Show source" tool bar button. 

### How to show the source in Visual Studio
If Visual Studio is already started with the same solution as the model, Dependinator will send a signal to that VS instance to show the code file. Otherwise, a new window is pops up and shows the source. In the title bar, there will be a "Show in Visual Studio" button, which if pressed, will start Visual Studio for that solution and when done show the source file.

### How to open Dependinator from within Visual Studio
There is a Dependinator Visual Studio extension, which supports integrating Dependinator with Visual Studio. The extension is installed during the installation of Dependinator, or if you use one of the "Open in Visual Studio..." alternatives. Once the extension is installed, thee will be an "Open in Dependinator..." tool menu item, which will start Dependinator and try to locate the node that corresponds to the active source file. You can also right-click on a file in the solution explorer.   
 
## Misc
### How to show a Go language code model
Dependinator natively supports .NET solutions and assemblies, but also supports viewing models based on a .json files, which contain s model data. The format of these files is very simple and thus it is quite easy to create third party parsers, which parses some language files and produces json file model. An example of such a parser is the [Dependinator Go parser](https://github.com/michael-reichenauer/depgoparser), which parses Go files and produces a json model file.  

### How to update Dependinator
The Dependinator application is automatically updated whenever a new release is available. 

### How to save the model
The model layout is automatically saved within a minute after some changes have been done. The saved file contains layout information like node size, position and line bends. The file is saved next to the data source file. E.g. for a solution, the model layout file is saved next to the solution file, with the extension ".dpnr"

### How to solve merge conflicts
In case of conflicts in the ".dpnr" file when merging or updating, you can just select one of the conflicting rows, or delete both. In the worst case, the node will be a little "off", which can be adjusted the next time. 
 
