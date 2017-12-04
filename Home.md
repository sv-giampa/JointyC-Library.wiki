# JauntyC Wiki

In this wiki, you can find tutorials, documentation and other useful details about the JauntyC Library.

## What is JauntyC?
JauntyC is a Java library useful to design and maintain compilers in your Java projects.

It is divided in two main modules:
1. The anlysis framework:
is useful to implement new lexers and parsers from scratch, by only specifying lexical and grammar rules. It includes the interfaces and objects to define semantic analysis, in a very simpler way, according to the Syntax-driven semantic analysis.
2. The Jaunty Definition Language Compiler (JDL Compiler): its use is the most recommended, to design and maintain complex parsers or compilers. It is based on the first module, and must be integrated with it to realize semantic analysis.
