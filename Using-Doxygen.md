# Installation

For the installation see [here](https://www.doxygen.nl/manual/install.html).  

You will also need to install [graphviz](https://www.graphviz.org/) and add it to PATH, since it is used to generate class diagrams

# Usage

## Document Code

Document the code in the way described [here](https://www.doxygen.nl/manual/docblocks.html).

For member variables and such, use 
```C#
private float b ///< COMMENT HERE
```

For functions write a Comment block directly above:
```C#
/**
COMMENT HERE
*/
public void DoSomething()
{

} 
```

## Generate Documentation

To generate documentation go to main directory (where the "Doxyfile" is located) and run the command 
```console
doxygen
```
This will generate all documentation in the doxygen folder

## Editing the Doxyfile

You can edit the Doxyfile file to change the behaviour of doxygen, but I have zero knowledge about this.