This guide will cover how to move source from source physical files onto the IFS, which can then be used with Git to push your source onto GitHub.

### Moving source to the IFS / Using SYNC.
For now, don't worry about compiling your source on the IFS - the most important thing is to get all the source onto the IFS first. The build file can handle moving stuff back to physical files for you.

If you're reading this, it will be assumed that you have Relic installed. The SYNC programs comes as part of Relic and it allows you to sync all source in a library into a directory & sub directories. SYNC will also generate a build file to start with which will contain `CPYFRMSTMF` for each source member, as well as `CRTSRCPF` for each SPF.

For example, if I do `wrkobj #relic/*all *file` on green screen (I use #RELIC as the Relic development library), the directory content looks a bit like this:
```
Object      Type      Library     Attribute
EVFEVENT    *FILE     #RELIC      PF       
EVFTEMPF01  *FILE     #RELIC      PF       
QSOURCE     *FILE     #RELIC      PF       
QSQLTEMP1   *FILE     #RELIC      PF       
```

As you can see, there are multiple physical files within this library. Now is a good time to get rid of useless PFs like `EVFEVENT` and `QSQLTEMP1` as SYNC will also 'sync' these. If I was to now run SYNC over the #RELIC library with `CALL SYNC '#RELIC'`, this is the result:
```
Getting #RELIC/EVFEVENT.. 
> RELIC     ...completed  
> SYNC      ...completed  
Getting #RELIC/EVFTEMPF01.
> RELIC     ...completed  
> SYNC      ...completed  
Getting #RELIC/QSOURCE..  
> RELIC     ...completed  
> RELICGET  ...completed  
> SYNC      ...completed  
Getting #RELIC/QSQLTEMP1..
> RELIC     ...completed  
> SYNC      ...completed  
```

And if we look in our current directory with `WRKLNK`, you can see a new directory with the same name as the library has been created (#RELIC). If you `WRKLNK '#RELIC/*'`, you'll see there is a folder for each of the physical files and a default build file:
```
Object link            Type
build.txt              STMF
EVFEVENT               DIR 
EVFTEMPF01             DIR 
QSOURCE                DIR 
QSQLTEMP1              DIR 
```

Each folder contains the corresponding members (check for yourself) and the correct extension. You can use this directory as the root for your GitHub repository. You should use the generated build file and add to it, this saves you having to write all the `CPYFRMSTMF`s yourself. You should delete any of the source that is unneeded (like EVFEVENT or QSQLTEMP1) and also remove the relevant commands for them from the build file.

You can read on how to create a build file [here](https://github.com/Club-Seiden/RelicPackageManager/wiki/Relic-Build-file).

### How to get this folder into a GitHub repo
To come..