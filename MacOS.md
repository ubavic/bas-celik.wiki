## Detaljno macOS uputstvo

Razni načini upotrebe na macOS-u su opisani u [vodiču za upotrebu](https://ubavic.rs/e-documents/?usage=read-id&os=mac)

Takođe, Milan Stevanovic je detaljno opisao upotrebu na macOS-u https://gist.github.com/milanstevanovic/0c45d50713af150207382de751fd7bc9

## Izvršne datoteke za macOS

macOS ne dozvoljava (jednostavno) pokretanje izvršnih datoteka koje nisu potpisane sa sertifikatom izdatog od Apple-a. Pri prvom pokretanju Baš Čelika, aplikacija neće biti pokrenuta, a pojaviće se upozorenje. U podešavanjima (_System Settings, Privacy & Security_) potrebno je dozvoliti pokretanje Baš Čelika (_Open Anyway_). [support.apple.com](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac)

## Kompajliranje na macOS-u

Projekat možete iskompajlirati u nekoliko koraka:

1. Instalirajte Xcode. U terminalu, pokrenite `xcode-select --install`. 
2. [Instalirajte Go](https://go.dev/doc/install)
3. Preuzmite zip Baš Čelik projekta sa [početne strane](https://github.com/ubavic/bas-celik) (veliko zeleno dugme *Code*).
4. Raspakujte zip na desktopu, i otvorite terminal u dobijenom folderu.
5. Pokrenite [instrukcije za kompajliranje](https://github.com/ubavic/bas-celik?tab=readme-ov-file#kompilacija) navedene u README datoteci (`go mod download` a zatim `go build -v`).
6. U folderu gde se nalazi kod pojaviće se izvršna datoteka koja se može pokrenuti prostim klikom. Izvršna datoteka se može prebaciti u direktorijum koji više odgovara, a folder sa kodom se može obrisati.

### Specifičnosti vezane za kompajliranje

Ukoliko se pojavi greška `ld: warning: ignoring duplicate libraries: '-lobjc'`, potrebno je iskompajlirati sa 

```shell
go build -ldflags="-extldflags=-Wl,-ld_classic,-no_warn_duplicate_libraries,-v" .
```

komentar korisnika sa redita (Sequoia 15, M1):

>I da, jos jedna napomena, `go build` mi nije prosao sa kloniranim repoom, ali jeste kad sam odradio obican Download repoa ( < > Code -> Download ZIP opcija na GitHubu).
>
>Koliko sam video, bio je neki error vezan za VCS stamping, I ako je suditi po resenjima sa neta, moguce ga je zaobici sa nekim flagom, ali nisam probao iskreno, jer mi je prosla ova druga opcija. 


## ePorezi

Baš Čelik dozvoljava prijavu na ePoreze pomoću Smartbox moda.

Luka Paunović je objavio prerađen [NexuAPR za macOS za MUP sertifikate](https://github.com/lukapaunovic/NexuAPR-MUP-macOS).

Pogledati i [ePorezi na macOS](https://gist.github.com/grakic/9a850411c3b9294ff0c226e4f914be35) od Gorana Rakića. Videti poslednje komentare za najnoviji status. 
