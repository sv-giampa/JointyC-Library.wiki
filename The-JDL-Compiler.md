The true strength of JauntyC is the Jaunty Definition Language Compiler, which allows to write the language specifics, defining lexicon and grammar, and to compile a parser from them. In this way it is possible change or extend the application language without worry about the parser. It is automatically recompiled at runtime, when your application creates it. To write a compiler using the JDL Compiler, two macro-steps must be followed:
1. Write your language grammar and lexicon.
2. Write an interpreter for syntax-driven semantics.

The first step requires you to know the Jaunty Definition Language. The second step requires to know the syntax-driven approach to semantic analysis and the syntax tree exploring machinery implemented by JauntyC.

Here there is an introduction to the JDL, to start writing language specifics.

# The Jaunty Definition Language
A JDL source should inserted in a *.jdl file. A *.jdl file is composed by three main parts, in this order:
1. Header
2. Lexicon
3. Grammar

The three parts are described in details in the following paragraphs.

## Comments
JDL supports Java/C-like commentation in the forms `/*<comment>*/` and `//<comment> <newline>`.

## Header
The first row of the header, and then of the *.jdl file, contains the language name definition:

```
language: nameOfYourLanguage;
```

where "nameOfYourLanguage" is a simple alphanumeric string wich could contain only underscores as special characters.
The definition of the language name, could be followed by some optional directive. At the moment only the "import" directive is supported:

```
import "path/to/another/jdl/file.jdl";
```

The import directive allows to compile another jdl file, to include the rules of another language into the current one.
This is useful to design languages in a modular style, and to allow the jdl code reusability.

For instance, imagine you have defined a language for arithmetical expressions. In this case you could create many interpreters for this same language. An interpreter could evaluate the expression on the fly. Another one could translate it in assembly or in a machine language. In both cases the language specifics are the same. In the second case, the expressions language could be a part of a more complex, peraphs object-oriented, language. In this case, the complex language should integrate the expressions language through an import directive. More details and examples are available in some tutorial.

## Lexicon
To specifiy the lexicon of your language, you must declare it just after the header. The lexicon must be specified in the following way:

```
//end of header

//start of lexicon
lexicon:{
   <lexicon rules>
}
//end of lexicon
```
The JDL introduces the concept of "type of token", already used by other compiler compilers. In other words, the lexical analysis consists in a classification of the found tokens. Each lexicon rule defines a type through the definition of a regular expression or a composition of other types and regular expressions. The language for regular expressions depends on the implementation of the lexer used by the JDL Compiler. Actually, the JDL exports the Java regular expression language, exactly. A very simple way to define a lexicon rule is the following:
```
myType = /myRegex/$;
```
In this code the character sequences `/` and `/$` define the start and the end of a regular expression, respectively.
A lexicon type can also be decorated by a short description, used by the parser to indicate the expected tokens:
```
myTypeWithDescription = /myRegex/$, "my description";
```
If the parser will throw an UnexpectedSymbolException (see the JavaDoc), it will indicate the `myTypeWithDescription` type through the `"my description"` string, in the list of the expected tokens.

### Lexer skips
The StandardLexer, used by the JDL Compiler, assumes that each non defined symbol or token must be skipped, simply ignored. For instance, if a *.jdl file defines only the following lexicon rule:
```
type = /hello/$;
```
then the string `"abc helloworld` will be lexed as `"hello"`. This may seems difficult to understand, but this approach simplifies the construction of many particular lexicon rules. The lexer can be instructed for non-skippable characters sequences, by simply adding a rule such as:
```
nonSkippable = /[^\s]/$;
```
This rule can be unused in the grammar definition, but it allows the lexer to skip only white spaces and nothing else.

In other cases we desire to skip specific character sequences composed by characters that we defined as non-skippable. In these cases a "skippable" type can be defined in the following manner:
```
! mySkippableType = /skippableRegex/$;
```
Note the `!` symbol before the type name.
For instance, suppose you want define Java-like comments for your language. If you define the following:
```
lexicon:{
    !comment = /(?s)(/\\*.*?\\*/|//[^\\n]*)/$;
    nonSkippable = /[^\s]/$;
}
```
The `nonSkippable` type says the lexer cannot skip `/*<any string>*/`, `//<any string> <newline>` and any other non blank token, because they are not indifferent to the language. But you want ignore the comments, because they have no important semantic mean in the scope of the compiling task. Then you can define the skippable `comment` token to override the `nonSkippable` rule, only for tokens that match the regex sepcified by the `comment` type itself.

### Composite types
Alternatively to single regex, a type can be declared as a composition of more types or regex in the following way:
```
compositeType = < [type,regex] [|,&] [type,regex] [|,&] ...>, "description";
```
the list between `<>` symbols can contain conjunctions (`&`) or disjunctions (`|`) of already defined types or regex,. Follows a simple example on composite types definition:
```
add = /\+/$;
sub = /\-/$;
mod = /\%/$;

operator = <add | sub | /\*/$ | /\//$ | mod | /\^/$>, "arithmetical operator";
```
The example above defines three arithmetical operators for addition, subtraction and modulus, the defines a more generic concept of operator. For the definition of a generic operator are used the already defined types and three regex for multiplication (`*`), division (`/`) and power (`^`). The same result of the above example can be obtained by defining the equivalent regex for the `operator` type:
```
add = /\+/$;
sub = /\-/$;
mod = /\%/$;

operator = /\+|\-|\*|\/|\%|\^/$, "arithmetical operator";
```
In this configuration a change to an operator must be replicated into the `operator` type, resulting in a difficult maintenance for more complex lexicons.

The composite operator definition offers a better method to modify or extend the lexicon of a language than the explicit declaration of a regex that is dependent by other types.

### Why default skips?


## Grammar
Grammar rules must be specified just after the lexicon in the following way:
```
//end of lexicon

//start of grammar
grammar:{
    <grammar rules>
}
//end of grammar
```
The JDL notation for grammar rules is based on the BNF (Backus-Naur Form) notation. So, a grammar rule is composed by a head, a production symbol (`=`) and a sequence of terminal and non-terminal symbols. As in BNF, a non-terminal symbol is the head of another grammar rule. A terminal symbol identifies a token type and must be prefixed by a `$` symbol.

For example:
```
lexicon:{
    int = /int/$;
    double = /double/$;
    varName = /[a-zA-Z_][a-zA-Z0-9_]*/$;
}
grammar:{
    declaration = type $varName;
    type = $int;
    type = $double;
}
```
The above language, is defined by two lexicon rules and three grammar rules. The parser created by this languge will recognize the following strings:
```
"int a"
"int b3"
"double a"
... and so on ...
```
The above grammar says that:
* a declaration is composed by a type, followed by a (terminal) variable name;
* a type can be "int"
* a type can be "double"

the same rules can be rewritten in the following, exactly equivalent, form:
```
//lexicon

grammar:{
    declaration = type $varName;
    type = $int | $double;
}
```
where the `|` symbol represents a disjunction between two production sequences, exactly as in regular expressions (see something about BNF: https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form).

The first rule appearing in the grammar (`declaration` in the above example) is called axiom. It is the first production rule the parser will try to match the input string.

According to the software engineering principles, JDL does not and it want not support a lexerless approach. Even better JDL does not allow to specify ground terminal directly in grammar rules, as the standard BNF do. In fact, each terminal token, can be used as a grammar product if and onl if it is binded to a lexicon token type. This allows to have a more clear structure of the language and to reduce programming errors.

The JDL Compiler uses the StandardParser class of the analysis framework.

See the provided tutorials to get more specific details about grammar implementations.

## JDL Example
Here follows a very simple *.jdl example file, to explain its entire composition:

```
//start of header
language <your language name>;
import "<a *.jdl file name>";
import "<another import>";
...<other imports>...
//end of header

//start of lexicon
lexicon:{
   type1 = /regex1/$, "type1";
   type2 = /regex2/$, "type2";

   <...other lexicon rules...>
}
//end of lexicon

//start of grammar
grammar:{
   axiom = nonTerm1 $type2;
   axiom = $type1;

   nonTerm1 = $type1 nonTerm2 | $type2 axiom;
  
   <...other grammar rules (e.g. nonTerm2)...>
}
//end of grammar

//end of *.jdl file
```
