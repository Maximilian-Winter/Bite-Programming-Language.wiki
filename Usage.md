The easiest way to get up and running is to use the REPL(Read Evalue Print Loop) in the Bite CLI, just start the bitevm.exe without commandline arguments. A main module is already created for you! So you can start with the actual code. You can exit REPL session by entering `exit`

```
     Bite Programming Langauge v0.1 (c) 2022

     Bite REPL(Read Evaluate Print Loop)
     
     type 'declare' to declare functions, structs and classes
     type 'reset' to reset the module
     type 'help' for help.
     type 'exit' or ^Z to quit. type 'help' for help.
     > var a = 5;
     > var b = 42;
     > PrintLine(5 + 42);
     47
     >

```
The easiest way to run a script file, is again the use of the Bite CLI with commandline arguments.

The following command will compile the bite modules in `.\TestProgram` and start execution.

```
  bitevm -p .\TestProgram
```

Another way to get up and running is to use the Bite dll in C# to create an instance of the `BITECompiler` class and call the `Compile()` method. The only argument is an `IEnumerable<string>` that takes a collection of strings that contain the Bite code of each module. For this sample the modules are being loaded from disk, but they can come from memory as they are compiled during runtime.

```c#
        IEnumerable < string > files = Directory.EnumerateFiles(
            ".\\TestProgram",
            "*.bite",
            SearchOption.AllDirectories );

        BITECompiler compiler = new BITECompiler();

        BiteProgram program = compiler.Compile( files.Select(File.ReadAllText));

        program.Run();
```