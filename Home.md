

In this wiki we only put information about development of TraceProv. For usage information please refer to [the project website](http://opendatatrentino.github.io/traceprov)

Generally, for contributing to TraceProv we follow the same guidelines and procedures described in <a href="https://github.com/opendatatrentino/tod-commons/wiki" target="_blank">tod-commons wiki</a>

### Scripting engine

TraceProv Java library can run Javascript code. Scripts written within TraceProv must work in all these environments:

* NodeJs
* HtmlUnit
* Rhino


#### Developing in Javascript/Typescript


For scripting we develop in  [Typescript](http://www.typescriptlang.org/) version [1.7.3](http://www.typescriptlang.org/Content/TypeScript%20Language%20Specification.pdf), a typed superset of Javascript, which transpiles to Javascript. Typescript implements [EcmaScript 6 features](http://kangax.github.io/es5-compat-table/es6/) plus  adds a type system, the only thing that ES6 notably lacks. The typesystem is powerful enough to fully model complex libraries such as JQuery. The Typescript compiler can run natively on Node.js/Rhino and compiles to readable Javascript. 

To develop as IDE we use <a href="https://www.visualstudio.com/en-us/products/code-vs.aspx" target="_blank">Visual Studio Code (VSC)</a>, as it best supports Typescript. Don't worry, even if it is from Microsoft it works in Windows, Linux and Mac, and it's open source. 


To compile in VSC:

Fire VSC and do `File->Open Folder`

`Ctrl-Shift-B` runs for ever the compiler which watches for changes of `.ts` files. If build in the editor doesn't work just compile by running 

```bash
tsc
``` 
in the command prompt.


#### Testing scripts
 Javascript testing is done with <a href="http://jasmine.github.io/"  target="_blank">Jasmine framework</a>. It can be run from Maven  with
 
 To run only Javascript tests:
 
 ```bash
 mvn jasmine:test
 ``` 
 
 To start server for interactive development:
 
 ```bash
 mvn jasmine:bdd
 ``` 
 

### Tracel

TracEL is a functional expression language which is a subset of Javascript ES6.  TracEL parsing is done by <a href="http://www.typescriptlang.org/">typescript compiler</a> running on <a href="https://developer.mozilla.org/en-US/docs/Mozilla/Projects/Rhino" target="_blank">Rhino interpreter</a>, launching exceptions on unsupported language elements we find in <a href="https://github.com/Microsoft/TypeScript/blob/master/src/compiler/types.ts" target=_"blank"> typescript AST (_Abstract Syntax Tree_)</a>.


 



