Dependinator visualize program structure and dependencies in a map-like interface to make it easier to understand and refactor the architecture.
## Table of Contents
  * [How to start using Dependinator](#how-to-start-using-dependinator)
  * [How to tryout Dependinator with the included example model](#how-to-tryout-dependinator-with-the-included-example-model)
  * [How to adjust the model layout](#how-to-adjust-the-model-layout)
  * [How to use the node toolbar buttons](#how-to-use-the-node-toolbar-buttons)
  * [How to use the Dependency Explorer](#how-to-use-the-dependency-explorer)
  * [How to show the source code](#how-to-show-the-source-code)
  * [How to use the](#how-to-use-the)
  * [How to hide/suppress nodes and dependencies](#how-to-hide-suppress-nodes-and-dependencies)
  * [How to Search and go to a node](#how-to-search-and-go-to-a-node)
  * [How to show hidden nodes](#how-to-show-hidden-nodes)

### How to start using Dependinator
Install he [latest release](https://github.com/michael-reichenauer/Dependinator/releases/latest) and start the application. Click on the "Open File" link and select a .Net exe or dll file or a Visual Studion .sln file. Dependinator will parse the assemblies and show the structure of the code, with lines representing references/dependencies.

### How to tryout Dependinator with the included example model
I you just want to tryout Dependinator, there is an "Open example model" link in the open model view, which will open the included example model (of the Dependinator.exe). 

### How to adjust the model layout
* Click on a node and drag it
* Click a line and drag the line

### How to use the node toolbar buttons
Clicking on a node will show a toolbar with some useful buttons. These are:
* Increase node size. Often used to make an important node mor visible
* Decrease node size, used to make a node less visible
* Show Dependency Explorer, used to explore references to and from that node and its sub nodes.
* Show source, for types and members, the source code can be shown.

### How to use the Dependency Explorer

### How to show the source code
 

### How to use the 
### How to hide/suppress nodes and dependencies
A project often has code that is necessary, but very interesting from a dependency view point. E.g. utility functions. These might be references from al over the system and would make the model unnecessary complex. These nodes can be hidden/dimmed by use the nodes menu toolbar button and select "Hide ...". The node will be grayed and and all references to the nodes and its children will be hidden as well.

### How to Search and go to a node

### How to show hidden nodes
Nodes (and dependencies) that have been hidden can be shown by either select the hidden node and use the nodes menu toolbar button and select "Show ..." or select the node in the main window menu toolbar button in the "Show hidden ..." sub-meny.
  