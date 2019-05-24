Once you have installed the package manager, it effectively becomes self-updating - but first we need to get it installed and running on your system. There is currently a [big discussion](https://github.com/Club-Seiden/RelicPackageManager/issues/5) about how someone should install Relic for the first time, so you may want to read that for opinions + add your opinion.

Currently, the methods are quite manual which is the downside - but the process is simple. **After doing any of the installation steps**, make sure you [update Relic](How-to-update-RPM) using `RELICGET` (always update with the latest release too).

### Summary..
1. `CRTLIB #RELIC`
2. `CRTSRCPF FILE(#RELIC/QSOURCE) RCDLEN(112)`
3. Put RELIC.SQLRPGLE from the Relic repo into a source member called RELIC.sqlrpgle within `#RELIC/QSOURCE`
4. Put RELICGET.CMD from the Relic repo into a source member called RELICGET.cmd within `#RELIC/QSOURCE`
5. `CRTSQLRPGI OBJ(#RELIC/RELIC) SRCFILE(#RELIC/QSOURCE) SRCMBR(RELIC) COMMIT(*NONE) OPTION(*EVENTF) RPGPPOPT(*LVL2) REPLACE(*YES)`
6. `CRTCMD CMD(#RELIC/RELICGET) PGM(*LIBL/RELIC) SRCFILE(#RELIC/QSOURCE) SRCMBR(RELICGET) REPLACE(*YES)`
7. [Update Relic](How-to-update-RPM) for the rest of the programs to be installed

### How to install via RDi

1. You'll need to get the source from this repo into a source member or IFS file - FTP / Copy+Paste via Rational Developer for i. I've been using `#RELIC` as my development library, but the choice is your.
2. `CRTSQLRPGI OBJ(#RELIC/RELIC) SRCFILE(#RELIC/QRPGLESRC) SRCMBR(RELIC) COMMIT(*NONE) OPTION(*EVENTF) RPGPPOPT(*LVL2) REPLACE(*YES) DBGVIEW(*SOURCE)` to compile.
3. **You will** also need a command over the RELIC program. `RELICGET.CMD` exists within this repo, you should be able to copy the source from that and create it using `CRTCMD`.
5. [Update Relic](How-to-update-RPM) for the rest of the programs to be installed

**[You can find a video guide to install Relic with RDi here](https://www.youtube.com/watch?v=6v5SSx7sHOA&feature=youtu.be)**

### How to install via Git (or ZIP file)

1. Do a `git clone https://github.com/Club-Seiden/RelicPackageManager.git /home/[USER]/Relic/` where `[USER]` is your user profile name (you also have to create the Relic directory). 
2. Compile RELIC.RPGLE from the IFS (I use #RELIC as the library, you can use any) using `CRTSQLRPGI` with `COMMIT(*NONE)`.
3. You'll need to compile RELICGET.CMD as well, and use it with `CRTCMD` over the RELIC *PGM you created. You will need to make an SPF to create the command, but make sure you create the RELIC *PGM first.
4. [Update Relic](How-to-update-Relic) for the rest of the programs to be installed

If you're getting `error: SSL certificate problem: unable to get local issuer certificate while accessing`.. while attemping to clone, put `GIT_SSL_NO_VERIFY=true` infront of `git clone` and it should clone successfully.

If you don't have Git, you at least need to get the source from GitHub onto the IFS. You could FTP a release ZIP and then use [`JAR` or `UNZIP`](https://github.com/Club-Seiden/RelicPackageManager/issues/1) to unpack it to the IFS - then you can follow on from step 2.

**[You can find a video guide to install Relic with Git here](https://www.youtube.com/watch?v=bVNusxDSmWY&feature=youtu.be)**