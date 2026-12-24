# Azote

Un navigateur Chromium qui prend peu de mémoire. Le moteur est celui d'[Helium](https://helium.computer), tout le reste est en Rust.

Ce dépôt contient seulement les versions à télécharger.

## Installer
Il faut Linux 64 bits, un bureau Wayland, Helium et curl.
```
curl -L https://github.com/ManBoyx/azote/releases/latest/download/azote-linux-x86_64.tar.gz | tar xz && ./azote/installe.sh
```
Pas besoin d'être administrateur. Pour l'enlever : `./azote/installe.sh retire`.

## Mises à jour
Quand une version sort ici, Azote la propose à son démarrage. Il ne l'installe que si tu cliques, et seulement si elle est signée.

## Logiciels compris
- uBlock Origin Lite, de Raymond Hill, sous [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html) : [code source](https://github.com/uBlockOrigin/uBOL-home).
- Polices Inter, Gelasio et Atkinson Hyperlegible, sous licence OFL 1.1.
