[[_TOC_]]

# Structs

## BPXmlAttribute

![image](uploads/dd5ae83ca884cae7169e875d5c344c5f/image.jpg)

This struct represents an attribute of a node of an XML file. It consists of the attribute's name and its value.

## BPXmlNode

![image](uploads/a108fbfad851b6104f4355757b7251a9/image.jpg)

This struct represents a node of an XML file. It consists of the node's **tag** (the name), **value** (the content between the tags), and an array of **attributes** represented by [BPXmlAttribute](#BPXmlAttribute) structs.

# Classes

## Parser

### Static Functions

#### Create Parser

![image](uploads/e8c7b46566e6b5d7fe01f696807758dc/image.jpg)

Creates a new [Parser](#parser) object reference.

#### Set Content

![image](uploads/285fb3fd970ad16034b752b9aa5a8827/image.jpg)

This node does nothing else than to call the [Parser's](#parser) member function [Set Content](#set-content-1). Having this (static) function allows that you can drag a [BPXmlNode](#bpxmlnode) struct reference and call "Set Content" directly on it. This only matters for users with enabled context sensitivity: Every other user would also see the member function.

#### Append Node

![image](uploads/51d3f8c2149c37223d6e0c32d3c40308/image.jpg)

This node does nothing else than to call the [Parser's](#parser) member function [Append Node](#append-node-1). Having this (static) function allows that you can drag a [BPXmlNode](#bpxmlnode) struct reference and call "Append Node" directly on it. This only matters for users with enabled context sensitivity: Every other user would also see the member function.

### Events / Delegates

#### On Next Node

![image](uploads/88db21a156ca3871b33b3cb70b831e45/image.jpg)

This delegate gets called when the iterator created by [Start Parsing](#start-parsing) reaches the next node. It has one [BPXmlNode](#bpxmlnode) struct parameter representing the current node.

#### On Parsing Finished

![image](uploads/8ed7905b82935bbce495976920b763d2/image.jpg)

This delegate gets called right after the last [On Next Node](#on-next-node) call. It has no parameters.

### Public Member Functions

#### Append Node

![image](uploads/4dfde047f6de61ea618f5b29b4ab6304/image.jpg)

This node allows to append a new XML node represented by a [BPXmlNode](#bpxmlnode) struct to a specified parent node, also represented by a [BPXmlNode](#bpxmlnode) struct.

#### Get Root

![image](uploads/d89c2874af11d43d86b0ebe68b9baf9a/image.jpg)

This node returns a [BPXmlNode](#bpxmlnode) struct representing the root node of a currently loaded XML file.

#### Load File

![image](uploads/dd64103e0e56a3a75f65edfbf4c2ebd3/image.jpg)

Loads the file at the specified path. It has to be absoulte and include the `.xml` extension.

#### Start Parsing

![image](uploads/startparsing/image.jpg)

Starts the parsing process. It calls the [On Next Node](#on-next-node) delegate on each node parsed. When the On Next Node delegate for the last node was triggered it calls the [On Parsing Finished](#on-parsing-finished) delegate.

#### Set Content

![image](uploads/setcontent/image.jpg)

Changes the content between two tags.

#### Save File

![image](uploads/savefile/image.jpg)

Saves the changes to the disk. By default, the path of the loaded file is used but this can be overwritten with the optional "Overwrite Path" parameter. It has to be an absolute path including the `.xml` file extension.

#### Unload File

![image](uploads/unloadfile/image.jpg)

Frees the allocated resources.