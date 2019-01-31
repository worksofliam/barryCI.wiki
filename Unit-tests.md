barryci can integrate unit test results right into results page. For barryci to understand a unit test result, the standard out from the program call (defined in the `test` attribute) must match a certain format. In barryci, tests will always run after a successful build.

barryci can understand two different lines in the standard out.

| Output | Meaning |
|-------------|--------------------------------------------|
| `s:program.c` | indicates that 'program.c' was successful. |
| `f:program.c` | indicates that 'program.c' has failed.     |

You can define the test command to run in your `barryci.json` file.

It is possible to achieve this in a `makefile`.

```
tests: json1.test json2.test json3.test
  @echo "Ran tests!"

%.test:
  -system -si "CRTRPGMOD MODULE($(BIN_LIB)/$*) SRCSTMF('test/$*.rpgle') DBGVIEW($(DBGVIEW))"
  -system -si "CRTPGM PGM($(BIN_LIB)/$*) BNDDIR($(BIN_LIB)/NOXDB)"
  -system "call $(BIN_LIB)/$*" && echo "s:$*.rpgle" || { echo "f:$*.rpgle"; exit 1; }
```

Programs are simply ran. If the program crashes it fails, others is successful.