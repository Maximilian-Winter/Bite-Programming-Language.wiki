You can download the Bite CLI known as bitevm (here)[http://link.to.bitevm]

# The REPL

The easiest way to get up and running is to use the REPL (Read Evaluate Print Loop) in the Bite CLI. Start `bitevm` without command line arguments. A main module is already created for you, so you can start with the actual code. 

You can exit REPL session by entering `exit`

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
> exit

!!! Goodbye !!!

```

# Executing Bite modules

If you'd like to build full programs with modules, create `.bite` modules, and run them with `bitevm` using the command line arguments `-p` or `-i`

`-p` - specify the path containing all the `.bite` modules to be included in your program

The following command will compile the bite modules in the folder `.\TestProgram` and start execution.

```
  bitevm -p .\TestProgram
```

`-i` - specify individual `.bite` modules to be included in your program

The following command will compile the bite modules `main.bite` and `hello.bite` in the current folder and start execution.

```
  bitevm -i main.bite hello.bite
```

# Compiling the Bite CLI

The `Bite.Cli` project outputs a self-contained executable in `bin\<Configuration>\net462\ILMerge\bitevm.exe` where `<Configuration>` is your current configuration, i.e. either `Debug` or `Release`.
