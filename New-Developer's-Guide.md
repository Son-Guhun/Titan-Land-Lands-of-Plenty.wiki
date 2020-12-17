This is a guide mostly pertaining to LoP development in the World Editor. It will not talk about python scripts and their functionality in depth.

Titan Land: LoP is a project with tens of thousands of lines of code, more than 100 libraries and hundreds of triggers. Therefore, it can take a while to be able to fully grasp how the project works. Hopefully this learning period can be reduced by following this guide.

## Basic Libraries
These libraries are used pretty much everywhere, and knowing what they do is required in order to understand the codebase.

### Hashtable Libraries
Hashtables are probably the most important feature ever added to JASS, as arrays are very limited in the language (for example, they can't be passed as arguments and have a maximum size of 32768). Without Hashtables, LoP would be practically impossible, as many data structures in the map have sizes that vastly outscale the maximum size allowed for JASS arrays and a lot of data is stored using handle IDs, which are also greater than the array index limit.

One of the most revolutionary libraries ever created for JASS was NewTable, made by the user Bribe. It allows for
