## Using the library

If you use gradle/maven or some other build system you can add the library as a dependency from JitPack - [follow the instructions on this page](https://jitpack.io/#bdew-wurm/bdew_server_mod_tools/master-SNAPSHOT).

Otherwise you will need to add the Jar in a way that your IDE and compiler understands.

At run time you need to specify that your mod depends on the library by adding this line to your properties file:

```
depend.requires=bdew_server_mod_tools
```

Or add bdew_server_mod_tools to your other dependencies if you already have one.

The library is loaded in the shared class loader so you don't need **depends.import** and can access it regardless if your mod uses **sharedClassLoader**.