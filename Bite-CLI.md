# CLI

The `Bite.Cli` project outputs an executable `bitevm.exe` that will compile and run a set of files in the specified location or start an interactive REPL session.

```
USAGE:

  bitevm.exe <OPTIONS>

OPTIONS:

  -m  (--main)  : The entry point of the program
  -p  (--path)  : The path containing the modules to be loaded
  -i  (--input) : A list of modules to be loaded
  -r  (--repl)  : Start bitevm in interactive mode (REPL)

```

The following command will compile the bite modules in `.\TestProgram` and start execution from the `MainModule` module.

```
  bitevm -m MainModule -p .\TestProgram
```
