## Verzije

Za Linux operativni sistem su dostupne verzije sa i bez grafičkog interfejsa. Verzija sa grafičkim interfejsom je dostupna u okviru datoteke `bas-celik.linux.amd64.tar.xz`. Verzija bez grafičkog interfejsa je dostupna kao izvršna datoteka `bas-celik-cli.linux.amd64`. Verzija sa grafičkim interfejsom podržava i opcije komandne linije.

## Instalacija

Za verzije bez grafičkog interfejsa, dovoljno je preuzeti datoteku sa releases stranice, i omogućiti izvršavanje datoteke. Postupak je opisan na [*Exporting Data from a Serbian Residence Permit Card to PDF on Linux*](https://blog.rezvov.com/exporting-data-from-a-serbian-residence-permit-card-to-pdf-on-linux/)

Verzija sa grafičkim interfejsom se distribuira kao `xz` arhiva unutar koje se nalazi izvršni fajl i desktop datoteke (ikonica itd). Za pokretanje programa je dovoljno raspakovati `xz` datoteku a zatim pokrenuti datoteku koja se nalazi u `usr/local/bin` direktorijumu unutar raspakovanog direktorijuma.

## Preduslovi

Baš Čelik zahteva instalirane `ccid` i `opensc`/`pcscd` pakete. Nakon instalacije ovih paketa, neophodno je i pokrenuti `pcscd` servis:

```
sudo systemctl start pcscd
sudo systemctl enable pcscd
```

## Neoficijalna izdanja

Neki od korisnika pakuju Baš Čelik za repozitorije paketa:

+ [bas-celik-bin](https://aur.archlinux.org/packages/bas-celik-bin) @ Arch User Repository
+ [bas-celik](https://aur.archlinux.org/packages/bas-celik) @ Arch User Repository
+ [bas-celik-cli-bin](https://aur.archlinux.org/packages/bas-celik-cli-bin) @ Arch User Repository

