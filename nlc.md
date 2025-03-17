# About #

nlc.exe is the standalone compiler for NL, a .NET console applications which takes NL source files and produces .NET assemblies


# Compiler Options #

The current usage is very simple:

```

nlc.exe <filename|filename|...> <assembly name>

```

The compiler takes a pipe delimited list of one or file names as the first argument and produces an exe assembly with the name <assembly name>.exe by concatenating all of their text together.

Obviously, much work is to be done.

## Example (linux)

Create exe with runtimeconfig.json:

```
dotnet Nlc/bin/Release/net9.0/Nlc.dll samples/imperative\ fib\ console.nl fib
```

Run the resulting exe:

```
dotnet fib.exe
```

Output:

```
2
3
5
8
13
21
34
55
89
144
233
377
610
987
1597
```