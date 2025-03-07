## Komandna linija

Izvršna datoteka za Windows koja je dostupna za preuzimanje, je kompajlirana kao grafička aplikacija. Takve aplikacije ne mogu da ispisuju tekst u terminal u kom su pokrenute. Zbog toga, ako želite da vidite ispis u konzoli, potrebno je da preusmerite izlaz aplikacije. Na primer, u powershell-u:

```powershell
bas-celik.exe -help | more
```