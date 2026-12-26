<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/logo-clair.svg">
  <img src="media/logo-sombre.svg" alt="Azote" width="420">
</picture>

### Un navigateur avec du caractère.

**Français** · [English](README.en.md)

[**Télécharger**](#télécharger) · [**Voir le film**](https://manboyx.github.io/azote/) · [**Signaler un problème**](https://github.com/ManBoyx/azote/issues/new/choose)

</div>

![L'accueil d'Azote : l'heure, la recherche et les sites préférés, dans un cadre de verre](media/accueil.webp)

Azote cherche à prendre le moins de mémoire possible, sans ressembler aux autres. Le moteur est celui de [Helium](https://helium.computer), fondé sur Chromium. Tout ce qui l'entoure (la fenêtre, la barre, les réglages) est écrit en Rust.

> [!NOTE]
> Azote est en **bêta**. Il peut rester des défauts : garde un autre navigateur sous la main, et [dis-nous ce qui cloche](https://github.com/ManBoyx/azote/issues/new/choose).

## Le film

[![Extrait du film d'Azote](media/apercu.webp)](https://manboyx.github.io/azote/)

[**Regarder le film en entier**](https://manboyx.github.io/azote/) (5 min 17, avec le son)

## Ce qu'il fait

**La fenêtre prend la couleur du site.** Rien à régler. Et si tu préfères ta couleur, ou aucune, c'est dans les réglages.

| | |
|---|---|
| ![Azote sur un site jaune](media/couleur-1.webp) | ![Azote sur un site vert](media/couleur-2.webp) |

**La barre va où tu veux.** À gauche, à droite, en haut ou en bas, dépliée ou réduite à des icônes.

![La barre repliée, en thème sombre](media/colonne.webp)

**Tout se règle à côté de la page.** Tu vois le résultat pendant que tu changes.

![Les réglages ouverts à droite de la page](media/reglages.webp)

**Déjà dedans, sans rien installer :**

- **uBlock Origin**, pour les publicités
- **Persienne**, qui assombrit les sites trop clairs
- **Vitrail**, qui refait l'apparence de YouTube, Twitch et Gmail
- **Coffre**, pour tes mots de passe
- **Un assistant** à côté de la page, avec le service d'IA de ton choix
- **L'import** des favoris, de l'historique et des mots de passe de tes autres navigateurs

## Sur téléphone

Azote existe aussi sur Android, en toute première version. Tu choisis ton interface à l'ouverture : tout en bas, en colonne, ou une simple pastille.

| Au choix | Accueil | En bas | Colonne | Pastille |
|---|---|---|---|---|
| ![Choix de l'interface](media/android-interface.webp) | ![Accueil sur téléphone](media/android-accueil.webp) | ![Une page en mode sombre](media/android-page.webp) | ![Interface en colonne](media/android-colonne.webp) | ![Interface en pastille](media/android-pastille.webp) |

## Télécharger

### Ordinateur : V1 bêta 4

| Système | Fichier | Installer |
|---|---|---|
| **Ubuntu, Mint, Debian** | [azote_1.0.0-beta.4_amd64.deb](https://github.com/ManBoyx/azote/releases/download/v1.0.0-beta.4/azote_1.0.0-beta.4_amd64.deb) | `sudo apt install ./azote_1.0.0-beta.4_amd64.deb` |
| **Fedora** | [azote-1.0.0-beta.4.x86_64.rpm](https://github.com/ManBoyx/azote/releases/download/v1.0.0-beta.4/azote-1.0.0-beta.4.x86_64.rpm) | `sudo dnf install ./azote-1.0.0-beta.4.x86_64.rpm` |
| **openSUSE** | le même `.rpm` | `sudo zypper install --allow-unsigned-rpm ./azote-1.0.0-beta.4.x86_64.rpm` |
| **Arch, CachyOS, Manjaro** | [azote-1.0.0-beta.4-x86_64.pkg.tar.zst](https://github.com/ManBoyx/azote/releases/download/v1.0.0-beta.4/azote-1.0.0-beta.4-x86_64.pkg.tar.zst) | `sudo pacman -U azote-1.0.0-beta.4-x86_64.pkg.tar.zst` |
| **Autre Linux** | [Azote-1.0.0-beta.4-x86_64.AppImage](https://github.com/ManBoyx/azote/releases/download/v1.0.0-beta.4/Azote-1.0.0-beta.4-x86_64.AppImage) | `chmod +x Azote-*.AppImage`, puis l'ouvrir |
| **Windows 11** | [Azote-1.0.0-beta.4.exe](https://github.com/ManBoyx/azote/releases/download/v1.0.0-beta.4/Azote-1.0.0-beta.4.exe) | L'ouvrir |

Il faut un PC 64 bits. Sous Linux, prends une distribution de 2022 ou plus récente.

<details>
<summary><b>Tu as déjà Helium ? L'installation légère se met à jour toute seule</b></summary>

<br>

8 Mo seulement, sans droits d'administrateur. Il faut Linux avec Wayland, Helium et curl.

```sh
curl -L https://github.com/ManBoyx/azote/releases/latest/download/azote-linux-x86_64.tar.gz | tar xz && ./azote/installe.sh
```

Quand une version sort, Azote la propose à son démarrage. Il ne l'installe que si tu cliques, et seulement si elle est signée. Pour l'enlever : `./azote/installe.sh retire`.

</details>

### Android : V1 alpha 1

| Version | Taille | Pour qui |
|---|---|---|
| [**Azote léger**](https://github.com/ManBoyx/azote/releases/download/android-v1.0.0-alpha.1/Azote-leger-1.0.0-alpha.1.apk) | 3 Mo | Presque tout le monde. Il utilise le moteur déjà présent dans ton téléphone. |
| [**Azote**](https://github.com/ManBoyx/azote/releases/download/android-v1.0.0-alpha.1/Azote-1.0.0-alpha.1-arm64.apk) | 104 Mo | Ceux qui veulent le vrai uBlock Origin. Il embarque le moteur de Firefox et demande plus de mémoire. |

Il faut Android 10 ou plus récent. Android te demandera d'autoriser l'installation depuis ton navigateur.

## Bon à savoir

- **La barre d'Azote demande Linux avec Wayland.** Sous X11 et sous Windows, Azote marche, mais avec une barre d'onglets classique.
- **Ubuntu 24.04 et plus :** prends le `.deb`. Le système y bloque la protection des pages dans les AppImage.
- **Windows** affiche un avertissement, car le fichier n'est pas encore signé : « Informations complémentaires », puis « Exécuter quand même ». Au premier lancement, Azote télécharge son moteur (environ 200 Mo).
- **Les paquets et les APK ne se mettent pas encore à jour tout seuls.** Reviens ici pour la version suivante.
- **Tes autres navigateurs ne sont pas touchés.** Azote range tout dans son propre dossier.

## Vérifier un fichier

Les empreintes sont dans `SHA256SUMS.txt`, à côté de chaque version :

```sh
sha256sum --ignore-missing -c SHA256SUMS.txt
```

## Ce dépôt

Il contient les versions à télécharger, pas le code d'Azote.

**Logiciels compris**
- Le moteur de [Helium](https://github.com/imputnet/helium), sous GPL-3.0, livré sans modification dans les paquets Linux : [code source](https://github.com/imputnet/helium-linux). Au premier lancement, Azote en prépare une copie à son nom sur ton ordinateur.
- [uBlock Origin](https://github.com/gorhill/uBlock) et [uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home), de Raymond Hill, sous GPL-3.0.
- [GeckoView](https://github.com/mozilla-firefox/firefox), de Mozilla, sous MPL-2.0, dans l'APK « Azote ».
- Polices Inter, Gelasio et Atkinson Hyperlegible, sous licence OFL 1.1.

**Dans le film :** piano d'après Salamander Grand Piano, d'Alexander Holm ; violoncelle, contrebasse, guitare et harpe d'après [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments). Tous sous [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), arrangés pour le film.

**Dans les captures :** les pages « Azote » et « Néon » viennent de Wikipédia, sous CC BY-SA 4.0.
