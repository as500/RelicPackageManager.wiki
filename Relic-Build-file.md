A build file comes with every package available, without one the package won't do anything. `build.txt` is not a CLP by another name. It is a script that looks a lot like CL commands, but being a script, it allows for variables. A build file is made up of sections. 

This is the syntax:
```
dependants:
    [dependants]
name:
    [Package Name]
version:
    [Version number]
monmsg:
    CPF0000
    SQL0000
    [Errors]
licenses:
    [PRODUCT_ID]
build:
    [Build commands here]
```

The license section allows you to check if the system the package is being installed on has certain licensed programs. If the system attempting to install does not have a LICPGM, it will deny the build. If you specify `ILE` or `DB2` as it's own licence, it will check for `5770ST1`.

The monitor-message is something similar to CLs `monmsg`. Anything error code noted in the `monmsg` section will be ignored if it occurs during the build stage.

When listing your build commands, there are variables you're able to specify to make your script more dynamic. When a ZIP is unpacked, all sources are placed into the IFS (which is why the SYNC tool which automatically places `CRTSRCPF` in the build file) so you will need to specify `CRTSRCPF` for each file to move them back into a SPF if you want to. Note, the build option should be last and the dependants should be first - the build file is read sequentially.

#### Variables

Pre-defined variables:
```
&DIR/     The directory all the source is unpacked to. (with the forward-slash)
&INTOLIB  The library the user wants all the objects to be made.
&NAME     Name that is specified in the build file.
&VER      Version that is specified in the build file.
&USER     The username of the user profile running `RELICGET`
```

You're able to define your own variables within your build file with the `&` character. If a line in the build file starts with `&`, it will assume you're defining a variable. The syntax is as follows:

```
&[key]:[value]
&SRCLIB:ZLIBSRC
&BUILDLIB:ZLIB
&DEV:WorksOfBarry
```

Variable names are up to 10 characters long (including the `&` character), but the values can be up to 128 characters long.

If I used this command to download / update Relic:
`RELICGET PLOC('https://github.com/Club-Seiden/RelicPackageManager/archive/0.001.zip') PDIR('RelicPackageManager-0.001') PNAME('#RELIC')`

And there was a bunch of commands like this:

```
CRTSQLRPGI OBJ(&INTOLIB/SYNC) SRCSTMF('&DIR/SYNC.SQLRPGLE') COMMIT(*NONE) REPLACE(*YES)

CPYFRMSTMF FROMSTMF('&DIR/RELICGET.CMD') TOMBR('/QSYS.lib/&INTOLIB.lib/QSOURCE.file/RELICGET.mbr') MBROPT(*ADD)
CRTCMD CMD(&INTOLIB/RELICGET) PGM(&INTOLIB/RELIC) SRCFILE(&INTOLIB/QSOURCE) SRCMBR(RELICGET) REPLACE(*YES)
```

They would actually run like this:

```
CRTSQLRPGI OBJ(#RELIC/SYNC) SRCSTMF('/home/LALLAN/RelicPackageManager/SYNC.SQLRPGLE') COMMIT(*NONE) REPLACE(*YES)

CPYFRMSTMF FROMSTMF('/home/LALLAN/RelicPackageManager/RELICGET.CMD') TOMBR('/QSYS.lib/#RELIC.lib/QSOURCE.file/RELICGET.mbr') MBROPT(*ADD)
CRTCMD CMD(#RELIC/RELICGET) PGM(#RELIC/RELIC) SRCFILE(#RELIC/QSOURCE) SRCMBR(RELICGET) REPLACE(*YES)
```

You could use the [build file for Relic](https://github.com/Club-Seiden/RelicPackageManager/blob/master/build.txt) as an example. *All examples shown may or may not work correctly. See the examples for more up-to-date build files.*

#### Build file comments
You're able to put comments into build files, for things like copyrights or to note when a certain thing is happening. Single comments must start with two forward slashes (`//`), block comments start with a forward slash followed by an asterisk and end with an asterisk followed by a forward slash. You can use comments anywhere in the build file, not just in the build section. Here's an example:

```
build:
    //HELLO
    
    /* swag swag
    swag swag
    swag swag swag */
    
    //hello

    ADDLIBLE &INTOLIB

    CRTSRCPF FILE(&INTOLIB/QDDSSRC) RCDLEN(112)
    CPYFRMSTMF FROMSTMF('&DIR/MAINSCRN.DSPF') TOMBR('/QSYS.lib/&INTOLIB.lib/QDDSSRC.file/MAINSCRN.mbr') MBROPT(*ADD)
    CRTDSPF FILE(&INTOLIB/MAINSCRN) SRCFILE(&INTOLIB/QDDSSRC) SRCMBR(MAINSCRN) OPTION(*EVENTF) REPLACE(*YES)

    CRTSQLRPGI OBJ(&INTOLIB/FFEDIT) SRCSTMF('&DIR/FFEDIT.SQLRPGLE') OPTION(*EVENTF) REPLACE(*YES) DBGVIEW(*SOURCE)
```

#### How can I test my build file?
If you've made a directory of your library/package and have a build file with the correct commands, you can use `RELICGET` with the `FETCH(*BUILDONLY)` parameter and the `PDIR` parameter pointing at the directory you have created. When using `*BUILDONLY` the `PLOC` parameter is useless.

For example, if I was testing #RELIC I might use 
`RELICGET PLOC('N/A') PDIR('#RELIC') PNAME('QTEMP') FETCH(*BUILDONLY)`