# FastConsole
It's never been so easy to print messages to the console. With FastConsole you can print simple values or super cool text with multiple colors. You can do all of this with easy and short syntaxes!  
* [Quickstart](#Quickstart)

### Wiki is under development, use the [README](https://github.com/TochaFh/FastConsole#readme) for a better documentation

# Quickstart
Quick guide with some examples to get you started with FastConsole.

## Print string
```c#
using FastConsole;
...

Out.Print("Hello, ");
Out.Println("world!");
```
...
Or better:
```c#
using static FastConsole.Out; // So we can directly access the static methods of the 'Out' class.
...

Println("Hello there");
NewLine(3);
Print("General Kenobi!");
```
## Simple colored print
```c#
using static FastConsole.Out;
using static System.ConsoleColor; // So we ddon't need to type 'ConsoleColor.' before the color name
...

Println("This is red!", Red);
Println("This is green on dark yellow", DarkYellow");
```