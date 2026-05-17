> [!IMPORTANT]
> Step by step instrukcije za instalaciju su dostupne u [vodiču](https://ubavic.rs/e-documents/?usage=install-bas-celik&os=linux).

## Verzije

Za Linux operativni sistem su dostupne verzije sa i bez grafičkog interfejsa. Verzija bez grafičkog interfejsa je dostupna kao izvršna datoteka `bas-celik-cli.linux.amd64`. 

Verzija sa grafičkim interfejsom je dostupna kao izvršna datoteka, ili kroz pakete Debian, Fedoru ili generičku distribuciju.

Verzija sa grafičkim interfejsom podržava sve opcije komandne linije koje podržava verzija bez grafičkog interfejsa.

## Preduslovi

Baš Čelik zahteva instalirane `ccid` i `pcscd` pakete. Nakon instalacije ovih paketa, neophodno je i pokrenuti `pcscd` servis:

```
sudo systemctl start pcscd
sudo systemctl enable pcscd
```

## Building form source on NixOS

Nix shell by [nikola-malinovic-kosmoy](https://github.com/nikola-malinovic-kosmoy) ([#52](https://github.com/ubavic/bas-celik/issues/52))

```nix
{pkgs ? import <nixpkgs> {}}:
pkgs.mkShell {
  nativeBuildInputs = with pkgs; [
    pkg-config
    go
    gcc
  ];

  buildInputs = with pkgs; [
    xorg.libX11
    xorg.libXcursor
    xorg.libXrandr
    xorg.libXinerama
    xorg.libXi
    xorg.libXext
    xorg.libXxf86vm # <--- Add this line
    libGL
    pcsclite
  ];

  shellHook = ''
    export PKG_CONFIG_PATH="${pkgs.pcsclite.out}/lib/pkgconfig:$PKG_CONFIG_PATH"
  '';
}
```

just run nix-shell and then follow the author's instructions.



## Neoficijalna izdanja

Neki od korisnika pakuju Baš Čelik za repozitorije paketa:

+ [bas-celik-bin](https://aur.archlinux.org/packages/bas-celik-bin) @ Arch User Repository
+ [bas-celik](https://aur.archlinux.org/packages/bas-celik) @ Arch User Repository
+ [bas-celik-cli-bin](https://aur.archlinux.org/packages/bas-celik-cli-bin) @ Arch User Repository

+ [srb-id-pkcs11-git](https://aur.archlinux.org/packages/srb-id-pkcs11-git) @ Arch User Repository
