Currently, you use Relic to download packages off the internet in the form of ZIP files.

### `RELICGET`
`RELICGET` consists of three required and two optional parameters.

1. Direct link to ZIP file - Usually provided by people offering the package.
2. 'Folder after extract' - Also provided by the people offering the package. This parameter is required in case the root directory is within a folder after the extract, read more below.
3. The library you'd like to use to install the programs.
4. If you're download a package from the web, you'll want to use `*FETCH`. `*BUILDONLY` is used for local testing of the build file.
5. If you'd prefer to print the output of `RELICGET` to a spool file, use `*SPOOL` on this parameter (`PLOG`). The default is `*DSP` (display).

```
RELICGET PLOC('https://github.com/RelicPackages/FFEDIT/archive/master.zip') PDIR('FFEDIT-master') PNAME('SOMELIB')
RELICGET PLOC('https://github.com/RelicPackages/RPGDYNARR/archive/master.zip') PDIR('RPGDYNARR-master') PNAME('SOMELIB')
```

### 'Folder after extract'?
Here's a brief explanation of 'Folder after extract'.

Let's say the RelicPackageManager repo looks like this

GitHub root
```
/RELICGET.cmd
/RELIC.sqlrpgle
/build.txt
```

When we download the repo as a ZIP file from GitHub, it turns into this.
```
/RelicPackageManager-master/
/RelicPackageManager-master/RELICGET.cmd
/RelicPackageManager-master/RELIC.sqlrpgle
/RelicPackageManager-master/build.txt
```

Because the root of the repo has been moved into the `/RelicPackageManager-master/` directory, we have to specify that in the 'folder after extract' parameter(2nd).