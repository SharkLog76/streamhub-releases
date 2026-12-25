# 🎬 StreamHub — Centre de Téléchargement Officiel (`v2.0.22`) — Windows 11, Google TV & Android Mobile

Bienvenue sur le dépôt de distribution public de **StreamHub** pour **Windows 11 (x64)**, **Google TV / Android TV** et **Android Mobile / Tablette**.

🌐 **[Site Web de Présentation Interactif](https://sharklog76.github.io/StreamHub/)** •
📚 **[Documentation & Wiki Complet](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Home.md)** •
🌍 **[Guide VPN & NordVPN Sync Auto](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Configuration-VPN-NordVPN.md)** •
💻 **[Dépôt Principal StreamHub](https://github.com/SharkLog76/StreamHub)**

---

### 📦 Télécharger la dernière version (`v2.0.22`)

👉 **[Télécharger StreamHub v2.0.22 (Dernière release officielle)](https://github.com/SharkLog76/streamhub-releases/releases/latest)**

- **Windows 11 — `StreamHub-win-Setup.exe`** *(Recommandé)* : Installeur complet avec icônes Windows, mises à jour automatiques **Velopack** et diffusion **Google Cast / DLNA / Miracast**.
- **Windows 11 — `StreamHub-win-Portable.zip`** : Archive portable autonome prête à l'emploi sans installation.
- **Google TV / Android TV — `StreamHub-AndroidTV.apk`** : APK dédié TV (`com.sharklog76.streamhub.tv`) 100 % D-Pad, décodeur audio **FFmpeg** (AC3 / E-AC3 / DTS / TrueHD / MP2 / FLAC / Opus), Google Cast / AirPlay / DLNA et contrôle parental ARCOM.
- **Android Mobile & Tablette — `StreamHub-Android.apk`** : APK tactile dédié (`com.sharklog76.streamhub.mobile`) avec rotation Portrait ↔ Paysage, anti-veille écran vidéo (`FLAG_KEEP_SCREEN_ON`), audio FFmpeg universel & diffusion Cast / AirPlay / DLNA.

---

### 🌟 Aperçu de l'Application (`v2.0.22` Multi-Plateformes)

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

### ⚡ Nouveautés & Points Forts (`v2.0.22`)

- **Correctif démarrage Windows `0xC000027B` (`v2.0.22`)** : nettoyage complet du dossier de publication avant packaging Velopack pour garantir les bibliothèques `System.Text.Json 9.0.8` exactes et ajout de la journalisation `startup_crash.log`.
- **Libération garantie du compte IPTV (`max_connections=1`) & Reprise Réseau/VPN (`v2.0.14`)** : fermeture synchrone des sockets TCP amont (`FIN`) avant toute bascule VPN/GeoVPN, passage en zone de notification, arrière-plan Android (`ON_STOP`) ou fermeture de l'app ; surveillance réseau temps réel (`NetworkChange` / `ConnectivityManager`) avec reprise automatique et catalogue exploitable hors ligne.
- **Relais IPTV sérialisé & enchaînement d'épisodes fluide (`v2.0.7` → `v2.0.13`)** : sérialisation stricte par hôte dans `IptvLocalBypassRelay`, conservation de la route et de l'`User-Agent` gagnants entre épisodes, contournement IPv4 `IP_UNICAST_IF` et préservation des `Range` de seek.
- **Détection automatique multi-signaux Intro/Outro (`v2.0.6`)** : chapitres MKV/MP4, sous-titres, énergie audio (`AudioEnergyObserverProcessor`) et apprentissage passif par série.
- **VPN Isolé sans privilèges admin (`wireproxy` 129+ pays, `v2.0.4` & `v2.0.12`)** : relais userspace isolé par flux sous Windows 11 avec vérification de handshake et rafraîchissement auto des endpoints NordVPN expirés.
- **Recentré sur Windows 11, Google TV & Android Mobile (`v2.0.5`)** : suppression de l'ancienne cible iOS pour concentrer les performances sur les 3 plateformes actives.
- **Interface Google TV / Android TV 100 % Plex (`v2.0.1` → `v2.0.2`)** : rail de navigation fixe, colonne genres indépendante, focus D-Pad garanti sur tous les menus, audio FFmpeg + downmix stéréo, anti-veille écran et diffusion Cast / AirPlay / DLNA.
- **Profils d'Usage IPTV & Contrôle Parental Français (ARCOM)** : profils Netflix/Disney+ isolés avec **code PIN** (4-8 chiffres), classification `TP / -10 / -12 / -16 / -18`, catégories logiques et mots-clés exclus. 👉 **[Voir le guide IPTV & Contrôle Parental](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Guide-IPTV-Plex.md)**
- **Géolocalisation & VPN Multi-Flux Universel** : Appli VPN Windows (NordVPN / Mullvad 0 mot de passe), NordVPN Jeton d'accès / SOCKS5 auto-repli, Mullvad & Surfshark 1 clic, import `.zip` WireGuard et import proxy multi-lignes. 👉 **[Lire le guide universel VPN](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Configuration-VPN-NordVPN.md)**
- **Interface Plex / Jellyfin Plein Cadre (`Ctrl+H`) & 5 Thèmes Cinéma** : *Plex Cinéma* (`plex_amber`), *Jellyfin Nébuleuse* (`jellyfin_purple`), *OLED Émeraude* (`oled_emerald`), *Cinéma Crimson* (`crimson_stage`) et *Saphir Boréal* (`arctic_blue`).
- **13 Plateformes SVOD/Audio + Sources Custom, Multi-Split (`Ctrl+S`), PiP (`Alt+P`) & Velopack** : DRM matériel 1080p/4K (PlayReady SL3000 & Widevine L1), AdBlock, zone de notification silencieuse et mises à jour automatiques.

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
- [🌍 Configuration VPN (NordVPN Sync Auto, WireProxy & Proxy)](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Configuration-VPN-NordVPN.md)
- [🎨 Dashboard Général & 5 Thèmes](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Dashboard-et-Themes.md)
- [🍿 Guide Complet IPTV Plex / Jellyfin](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Guide-IPTV-Plex.md)
- [⚡ Multi-Split-Screen, PiP, Raccourcis & VPN](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Multi-Split-PiP-et-VPN.md)
- [📺 Guide Google TV / Android TV](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Google-TV-et-Android-TV.md)
- [📱 Guide Android Mobile & Diffusion](https://github.com/SharkLog76/StreamHub/blob/main/docs/wiki/Android-Mobile-et-iOS.md)

---

### ℹ️ Informations Légales
Ce produit est sous licence propriétaire fermée. Aucun contenu multimédia ni abonnement n'est fourni. Tous droits réservés &copy; 2026 **StreamHub**.