

## Specifičnosti vezane za kompajliranje

Ukoliko se pojavi greška `ld: warning: ignoring duplicate libraries: '-lobjc'`, potrebno je iskompajlirati sa 

```shell
go run -ldflags="-extldflags=-Wl,-ld_classic,-no_warn_duplicate_libraries,-v" .
```