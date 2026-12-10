# 🎬 StreamHub — Centre de Téléchargement Officiel (`v2.0.2`) — Windows 11, Google TV, Android Mobile & iOS

Bienvenue sur le dépôt de distribution public de **StreamHub** pour **Windows 11 (x64)**, **Google TV / Android TV**, **Android Mobile / Tablette** et **iOS (iPhone & iPad)**.

🌐 **[Site Web de Présentation Interactif](https://sharklog76.github.io/StreamHub/)** •
📚 **[Documentation & Wiki Complet](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Home.md)** •
🌍 **[Guide VPN & NordVPN Sync Auto](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Configuration-VPN-NordVPN.md)** •
💻 **[Dépôt Principal StreamHub](https://github.com/SharkLog76/StreamHub)**

---

### 📦 Télécharger la dernière version (`v2.0.2`)

👉 **[Télécharger StreamHub v2.0.2 (Dernière release officielle)](https://github.com/SharkLog76/streamhub-releases/releases/latest)**

- **Windows 11 — `StreamHub-win-Setup.exe`** *(Recommandé)* : Installeur complet avec icônes Windows, mises à jour automatiques **Velopack** et diffusion **Google Cast / DLNA / Miracast**.
- **Windows 11 — `StreamHub-win-Portable.zip`** : Archive portable autonome prête à l'emploi sans installation.
- **Google TV / Android TV — `StreamHub-AndroidTV.apk`** : APK dédié TV (`com.sharklog76.streamhub.tv`) 100 % D-Pad, décodeur audio **FFmpeg** (AC3 / E-AC3 / DTS / TrueHD / MP2 / FLAC / Opus), Google Cast / AirPlay / DLNA et contrôle parental ARCOM.
- **Android Mobile & Tablette — `StreamHub-Android.apk`** : APK tactile dédié (`com.sharklog76.streamhub.mobile`) avec rotation Portrait ↔ Paysage, anti-veille écran vidéo (`FLAG_KEEP_SCREEN_ON`), audio FFmpeg universel & diffusion Cast / AirPlay / DLNA.
- **iOS (iPhone & iPad) — `StreamHub-iOS.ipa`** : Application native iOS 16+ (moteur universel **VLCKit**, AirPlay natif, Google Cast SDK, anti-veille `isIdleTimerDisabled`, contrôle parental ARCOM & Multi-Split) prête à installer via AltStore / SideStore / Sideloadly / TrollStore.

---

### 🌟 Aperçu de l'Application (`v2.0.2` Multi-Plateformes)

| Dashboard Général Plex (`Ctrl+H`) | Client IPTV Plex (Pays/Années & `✓ Lu`) |
| :---: | :---: |
| ![Dashboard Général Windows 11](assets/screenshots/streamhub_main_dashboard.png) | ![Client IPTV Plex](assets/screenshots/streamhub_iptv_plex.png) |

| Profils IPTV, Code PIN & Classification ARCOM | Config VPN Universelle (Tous VPN en 1 clic) |
| :---: | :---: |
| ![Profils IPTV ARCOM & PIN](assets/screenshots/iptv_profiles_arcom.png) | ![Config NordVPN Sync Auto](assets/screenshots/vpn_settings_nordvpn.png) |

| Multi-Split-Screen Hybride (IPTV + WebView) | Palette de Commandes (`Ctrl+K`) |
| :---: | :---: |
| ![Split-Screen](assets/screenshots/streamhub_splitscreen.png) | ![Palette de Commandes](assets/screenshots/streamhub_command_palette.png) |

| Accueil Google TV (D-Pad 1080p) | Multi-Écrans Google TV (Media3 + WebView) |
| :---: | :---: |
| ![Google TV Home](assets/screenshots/streamhub_tv_home.png) | ![Google TV Split](assets/screenshots/streamhub_tv_split.png) |

---

### ⚡ Nouveautés & Points Forts jusqu'à la `v2.0.2`

- **Refonte Google TV / Android TV façon Plex (`v2.0.2`)** : rail de navigation Plex fixe + colonne genres indépendante + Spotlight Hero Accueil, **suppression du mode PiP / Mini-PiP sur TV**, boutons focalisés toujours lumineux (fin du fond noir), validation de profil fiable avec barre d'enregistrement fixe + récupération de focus clavier, parser JSON streaming sans OOM (Films VOD garantis + TV en direct priorisée) et lecture ExoPlayer fluide (`DefaultHttpDataSource` + `DefaultLoadControl` + écriture progression hors thread UI).

- **Correctifs Google TV / Android TV — Focus Menus & Fluidité IPTV (`v2.0.1`)** : prise de focus D-Pad immédiate et verrouillage de l'arrière-plan sur tous les menus superposés (*Profils & PIN, Éditeur, Catégories/Mots-clés, Pays/Années, Audio/Sous-titres, Cast, Favoris, Playlists, Pays VPN*), navigation télécommande améliorée sur la recherche et les fiches Plex, et chargement ultra-rapide des listes Live/Films/Séries (cache mémoire + streaming GZip, sous-échantillonnage jaquettes `inSampleSize` + `LruCache`, lookups O(1) et EPG en lot).

- **4 plateformes maintenues officiellement (`v2.0.0`)** : Windows 11, Google TV (`StreamHub-AndroidTV.apk`), Android Mobile tactile (`StreamHub-Android.apk`) et iOS (`StreamHub-iOS.ipa`). 👉 **[Voir le guide Android Mobile & iOS](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Android-Mobile-et-iOS.md)**
- **Correctif Audio IPTV universel (FFmpeg / VLCKit) + Diffusion Cast / AirPlay / DLNA + Anti-Veille Mobile** : décodage AC3/E-AC3/DTS/TrueHD sur Android & TV, VLCKit sur iOS, relai LAN local pour Smart TV/Chromecast et maintien de l'écran actif pendant la lecture.

- **Rotation Portrait & Paysage automatique sur Smartphone Android (`v1.9.0`)** : Google TV / Android TV reste en paysage tandis que les téléphones s'adaptent automatiquement en portrait et en paysage (*Dashboard 2 colonnes, Catalogue/Paramètres/IPTV responsive, onglets horizontaux et Multi-Split 1×2*). 👉 **[Voir le guide Google TV / Android](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Google-TV-et-Android-TV.md)**

- **Correctif Connexion & Ajout IPTV Android / Google TV (`EPERM`) (`v1.8.9`)** : suppression du bind réseau forcé hors VPN et repli automatique vers la connexion système standard si un VPN/pare-feu rejette le contournement (`EPERM`), avec diagnostic explicite en cas de blocage OS. 👉 **[Voir le guide Google TV / Android](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Google-TV-et-Android-TV.md)**

- **APK Android Téléphone Paysage & Clavier sans voile plein écran (`v1.8.8`)** : orientation automatique `sensorLandscape`, suppression du clavier extract plein écran (`IME_FLAG_NO_EXTRACT_UI`), formulaires (*Catalogue, Paramètres, Profils, Modales*) défilables avec `imePadding()` et barre de recherche IPTV condensée en direct pour conserver champs, boutons et résultats visibles au-dessus du clavier. 👉 **[Voir le guide Google TV / Android](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Google-TV-et-Android-TV.md)**

- **Fiches Films & Séries façon Plex (`v1.8.6` / `v1.8.7`) : Photos Casting, Musique Thème, « Dans la même veine » & Audio/Mute IPTV Unifié (`Ctrl+M`)** : portraits réels des acteurs/doubleurs sur Films et Séries, musique thème BO/OST ambiante avec bouton mute `🔊 / 🔇` (coupée automatiquement lors de la lecture vidéo), carrousel **✨ Dans la même veine** filtré par le profil ARCOM actif, et contrôle Audio/Mute unifié barre supérieure/PiP/Split persisté sur tous les flux IPTV. 👉 **[Voir le guide IPTV & Contrôle Parental](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Guide-IPTV-Plex.md)**
- **Profils d'Usage IPTV instantanés (Netflix / Disney+), Code PIN & Classification Française ARCOM** : chaque membre de la famille dispose de ses propres favoris, Watchlist, playlists et reprises isolées (Windows 11 & Google TV), protégés par **code PIN** (4-8 chiffres) avec filtrage automatique du catalogue en cache O(1) + calcul asynchrone selon l'échelle française officielle **`TP` / `-10` / `-12` / `-16` / `-18`** + Mode strict Enfants. 👉 **[Voir le guide IPTV & Contrôle Parental](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Guide-IPTV-Plex.md)**

- **Géolocalisation & VPN Multi-Flux Universel (`v1.7.2` — Tous VPN)** : Appli VPN Windows (NordVPN / Mullvad 0 mot de passe), NordVPN Jeton d'accès / SOCKS5 auto-repli sans 407, Mullvad & Surfshark 1 clic, import `.zip` WireGuard (`ProtonVPN`, `CyberGhost`, `PIA`, `Windscribe`) et import proxy multi-lignes — barre supérieure auto-filtrée par flux (`SVOD`, `Custom` & `IPTV`). 👉 **[Lire le guide universel VPN](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Configuration-VPN-NordVPN.md)**

- **Interface Plex / Jellyfin Plein Cadre (`Ctrl+H`) & 5 Thèmes Cinéma** :
  - Disparition du bandeau latéral fixe pour offrir **100 % de l'écran** aux vidéos, avec barre supérieure glass unifiée (`Sources ▾`), Dashboard Général d'accueil (Reprises IPTV + Watchlist transversales) et **5 thèmes changeables à chaud** sur Windows 11 et Google TV : *Plex Cinéma* (`plex_amber`), *Jellyfin Nébuleuse* (`jellyfin_purple`), *OLED Émeraude* (`oled_emerald`), *Cinéma Crimson* (`crimson_stage`) et *Saphir Boréal* (`arctic_blue`).
- **Client IPTV Xtream Codes Natif (`FFmpegInteropX` / `Media3 ExoPlayer`)** :
  - **Filtres multisélectifs persistants `Pays` & `Années`** conservés après fermeture (Windows & Google TV) avec filtrage dynamique du bandeau latéral des catégories.
  - **Catalogue virtualisé ultra-fluide**, recherche avec debounce (`240 ms`), défilement molette naturel, sélection de pistes audio et bascule auto `.m3u8` / `.ts`.
  - **Suivi de lecture Plex** : Live TV + EPG, Reprises exactes avec suppression unitaire (`✕`) ou globale (`🗑 Tout retirer`), Watchlist, Playlists, marquage manuel **`✓ Lu`** / **`✓ Tout marquer lu`** + auto à 92 %.
  - **Auto-Skip Intro/Outro & Enchaînement Automatique** : chapitres FFmpeg ou délais configurables, compte à rebours HUD, enchaînement d'épisodes fluide inter-saisons (même depuis le Dashboard/Reprises).
  - **Catalogue Mini-PiP & HUD Plein Écran** : retour au catalogue sans couper la vidéo et contrôles plein écran auto-masquants au survol de la souris.
  - **Contournement VPN intégré** : liaison à l'interface réseau physique, routage `/32` Windows, relais HTTP local transparent et bascule multi-hôtes rapide.
- **13 Plateformes SVOD/Audio + Sources Custom & Multi-Split-Screen Hybride (`Ctrl+S`)** :
  - Netflix, YouTube, Twitch, Spotify, Deezer, Disney+, Prime Video, Crunchyroll, Apple TV+, Canal+, Pluto TV, Molotov TV, Plex — mixables en Multi-Split-Screen avec les flux IPTV (y compris sur Google TV avec tuiles ExoPlayer dédiées et sélecteur D-Pad).
- **Productivité & Confort Windows 11** :
  - **PiP Always-on-Top libre (`Alt+P`)** redimensionnable et déplaçable, **Plein Écran sans bordure (`F11` / `Alt+Entrée`)**, **Zone de notification silencieuse** (pause + mute auto), **Popups vidéo auxiliaires**, **AdBlock**, **DRM matériel 1080p/4K (PlayReady SL3000 & Widevine L1)** et **mises à jour silencieuses Velopack**.

---

### ⌨️ Raccourcis Clavier Windows 11

| Raccourci | Action |
| :--- | :--- |
| `Ctrl + H` | Afficher / masquer le Dashboard Général |
| `Ctrl + K` | Palette de commandes rapide |
| `Ctrl + S` | Multi-Split-Screen (SVOD & IPTV) |
| `Alt + P` | Picture-in-Picture (PiP) Always-on-Top |
| `F11` / `Alt + Entrée` | Plein écran sans bordure |
| `Ctrl + M` | Couper / Rétablir le son global |
| `Ctrl + Tab` | Passer au flux suivant |
| `F5` | Actualiser la source active |
| `Échap` (`Esc`) | Quitter plein écran, palette, PiP ou superposition |

---

### 📚 Guides Détaillés (Wiki)

- [🏠 Accueil du Wiki](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Home.md)
- [🌍 Configuration VPN (NordVPN Sync Auto, WireGuard & Proxy)](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Configuration-VPN-NordVPN.md)
- [🎨 Dashboard Général & 5 Thèmes](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Dashboard-et-Themes.md)
- [🍿 Guide Complet IPTV Plex / Jellyfin](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Guide-IPTV-Plex.md)
- [⚡ Multi-Split-Screen, PiP, Raccourcis & VPN](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Multi-Split-PiP-et-VPN.md)
- [📺 Guide Google TV / Android TV](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Google-TV-et-Android-TV.md)

---

### ℹ️ Informations Légales
Ce produit est sous licence propriétaire fermée. Aucun contenu multimédia ni abonnement n'est fourni. Tous droits réservés &copy; 2026 **StreamHub**.
