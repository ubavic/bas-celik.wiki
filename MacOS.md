## Izvršne datoteke za macOS

Kako macOS ne dozvoljava (jednostavno) pokretanje izvršnih datoteka koje nisu potpisane sa sertifikatom izdatog od Apple-a, nema mnogo smisla pružati izvršne datoteke za mac. Korisnici Apple uređaja moraju sami instalirati Go (prema uputstvu sa [zvaničnog sajta](https://go.dev/doc/install)), a zatim kompajlirati Baš Čelik. 

Projekat možete iskompajlirati u nekoliko koraka:

1. [Instalirajte Go](https://go.dev/doc/install)
2. Preuzmite zip Baš Čelik projekta sa [početne strane](https://github.com/ubavic/bas-celik) (veliko zeleno dugme *Code*).
3. Raspakujte zip na desktopu, i otvorite terminal u dobijenom folderu.
4. Pokrenite [instrukcije za kompajliranje](https://github.com/ubavic/bas-celik?tab=readme-ov-file#kompilacija) navedene u README datoteci.

## Specifičnosti vezane za kompajliranje

Ukoliko se pojavi greška `ld: warning: ignoring duplicate libraries: '-lobjc'`, potrebno je iskompajlirati sa 

```shell
go run -ldflags="-extldflags=-Wl,-ld_classic,-no_warn_duplicate_libraries,-v" .
```


komentar korisnika sa redita (Sequoia 15, M1):

>I da, jos jedna napomena, `go build` mi nije prosao sa kloniranim repoom, ali jeste kad sam odradio obican Download repoa ( < > Code -> Download ZIP opcija na GitHubu).
>
>Koliko sam video, bio je neki error vezan za VCS stamping, I ako je suditi po resenjima sa neta, moguce ga je zaobici sa nekim flagom, ali nisam probao iskreno, jer mi je prosla ova druga opcija. 

