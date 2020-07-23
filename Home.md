## Table of Contents
* [Usage](#usage)
   * [Creating the Parser](#creating)
   * [Loading a File](#loading)
   * [Event Bindings](#events)
   * [Start Parsing](#parsing)
   * [Manipulating a Node](#manipulating)
   * [Saving a File](#saving)

<a name="usage" />
# Usage

<a name="creating" />
## Creating the Parser

The first step is to create a Parser Object Reference using the [Create Parser](API/1.0#create-parser) node. You have to save the output of this node as a variable! Doing otherwise will result in a new parser being created every time you use the return value, making it useless.   
![image](uploads/88ade7167c214dd3c414f094f01db71b/image.jpg)

<a name="loading" />
## Loading the File

With your newly created Parser Object Reference you can call the [Load File](API/1.0#load-file) node. The path to the file has to be an absolute path and must include the extension `.xml`!
The Boolean that gets returned is for your error handling only. You can safely call all other parsing related nodes on a parser with no file: They will just do nothing.   
![image](uploads/a6ba356f92a39c6729c023b057228d6d/image.jpg)

<a name="events" />
## Creating the Event Bindings

At the current state (1.0) you can only parse a file with the help of events. In order to do so, we have to bind a custom event to the [On Next Node](API/1.0#on-next-node) delegate.  
**Tip:** If you drag the event pin of the "Bind Event to On Next Node" node to an empty space in your blueprint graph, you can create a custom event with the matching "Node" pin easily!

![image](uploads/b7e993860aa3f536f8f161219cf30446/image.jpg)

Now all you need to do is to use the [BPXmlNode](API/1.0#bpxmlnode) struct that is returned by the event to do what you want! You could simply save it away, or look for specific values / tags.

![image](uploads/f4f36c2c1081848ebd51307c01e07ae6/image.jpg)

You should also consider binding an event to the [On Parsing Finished](API/1.0#on-parsing-finished) delegate. Using this event you'll know when the parsing is done!

![image](uploads/615e493df0382a73191a8d4c5744cf50/image.jpg)

<a name="parsing" />
## Start Parsing!

To start the actual parsing process you have to simply call the [Start Parsing](API/1.0#start-parsing) node. It is as easy as that!

![image](uploads/f89af1cd76b067ab083b5f4e6586ca21/image.jpg)

<a name="manipulating" />
## Manipulating a Node

There are two ways to manipulate a node:
1. You can change its content / value using one of the [Set Content](API/1.0#set-content) nodes:

![image](uploads/2120b09a76c56027321f91f2f7c51149/image.jpg)

2. You can append new nodes to it using one of the [Append Node](API/1.0#append-node) nodes:

![image](uploads/27fb13b1f7fec52ccd4ee30e657f9444/image.jpg)

<a name="saving" />
## Saving your changes

When you are done you have to save your changes with the [Save File](API/1.0#save-file) node. By default, the file is saved with the same path used when loading, but you can override the location here with an absoulte path include the `.xml` extension.

![image](uploads/ecfa5855ab4020e7e0e0affc028ab2b3/image.jpg)
