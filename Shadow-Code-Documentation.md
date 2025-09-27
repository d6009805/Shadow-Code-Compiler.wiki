# Shadow Code Documentation

## Running a Program
- In order to run a program, use "(path)/Shadow Code Compiler/ShadowCodeCompiler/scc <filename>".

- It is recommended to add this path to your environmental variables: "(path)/Shadow Code Compiler/ShadowCodeCompiler/". This will allow you to use the "scc" command in the terminal.

## Basics
---
### Print
The `print` command displays text to the Scratch VM standard output
```
print "Hello World"
```
```
Output:
Hello World
```
### Variables
Use the command `var <varname> <varvalue>` to create a variable. Variable names cannot have spaces in them.
```
var foo "bar"
```
You can use a variable in other functions by using the "$" prefix.
```
var name "John"
print Hello world! I'm $name!
```
```
Output:
Hello world! I'm John!
```