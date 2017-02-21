

### Editor UI
[ACE in-browser editor](https://ace.c9.io/#nav=about)
Need some form of intellisense inside the editor...?

### C# Scripting
Roslyn creates in-memory assemblies that cannot be unloaded (CLR thing, nothing can or will be changed about it), so 500 users running 50 test runs means 25000 assemblies in memory until the app resets. So Roslyn is out.

Mono's scripting engine appears to be primarily for translating C# to C, or so almost every tutorial and blog post I could find were trying to illustrate. Cool capability, but not what we need.

The [CS-Script scripting engine](https://github.com/oleg-shilo/cs-script) appears to do exactly what we want and is extremely versatile.
