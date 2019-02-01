## User profile job description

When using the [`system` command](https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzahz/rzahzsystem.htm) in a `makefile`, the default library list is whatever is setup for the user profile. This may be a job description which is setup on the user profile.

To accomplish a change to the library list for each build, you may create a new job description in the build (`CRTJOBD`) with an initial library list, and then change the user profile to use that new job description (`CHGUSRPRF`).

This is not viable because it will affect any currently running build.

## Using `QSHELL` in make

In GNU Make, you can specify a shell using the `SHELL` variable ([docs](https://www.gnu.org/software/make/manual/html_node/Choosing-the-Shell.html)). It is possible for us to define QSH/QSHELL as our shell for the commands to run in. This would allow us to run multiple commands in a single job.

QSHELL contains the [`liblist` command](https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzahz/rzahzliblist.htm), which allows us to alter the library list for that job. This might be required when working with programs or sources that define tables/files.

```makefile
BIN_LIB=PRODDEVLIB
LIBLIST=$(BIN_LIB) TABLES_LIB
SHELL=/QOpenSys/usr/bin/qsh

all: myprograma.rpgle myprogramb.rpgle

%.rpgle:
	liblist -a $(LIBLIST);\
	system "CRTBNDRPG PGM($(BIN_LIB)/$*) SRCSTMF('./QRPGLESRC/$*.rpgle')";
```

This `makefile` would run the `liblist` and `system` command in the same job.

## Statically binding (where possible)

When using `CRTPGM` and `CRTSRVPGM` you can statically bind modules, service programs and binding directories.

You can do this within a `makefile`.

```makefile
BIN_LIB=PRODDEVLIB

tests: json1.test json2.test
	@echo "Tests build!"

%.test:
	system "CRTRPGMOD MODULE($(BIN_LIB)/$*) SRCSTMF('test/$*.rpgle') DBGVIEW(*SOURCE)"
	system "CRTPGM PGM($(BIN_LIB)/$*) BNDDIR($(BIN_LIB)/NOXDB)"
```