The true strength of JauntyC is the Jaunty Definition Language Compiler, which allows to write the language specifics, defining lexicon and grammar, and to compile a parser from them. In this way it is possible change or extend the application language without worry about the parser. It is automatically recompiled at runtime, when your application creates it.

## The Jaunty Definition Language
A JDL source should inserted in a *.jdl file. A *.jdl file is composed by three main parts, in this order:
1. Header
2. Lexicon
3. Grammar

The three parts are described in details in the following paragraphs.

### Header
The fisrt row of the header, and then of the *.jdl file, contains the language name definition:

    `language: nameOfYourLanguage;`

where "nameOfYourLanguage" is a simple alphanumeric string wich could contain only underscores as special characters.
The definition of the language name, could be followed by some optional directive. At the moment only the "import" directive is supported:

    `import "path/to/another/jdl/file.jdl";`

The import directive allows to compile another jdl file, to include the rules of another language into the current one.
This is useful to design languages in a modular style, and to allow the jdl code reusability.

For instance, imagine you have defined a language for arithmetical expressions. In this case you could create many interpreters for this same language. An interpreter could evaluate the expression on the fly. Another one could translate it in assembly or in a machine language. In both cases the language specifics are the same. In the second case, the expressions language could be a part of a more complex, peraphs object-oriented, language. In this case, the complex language should integrate the expressions language through an import directive. More details and examples are available in some tutorial.

### Lexicon

 to-do