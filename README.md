<div align="center">

<img src="./assets/wavy-banner.png" alt="Wavy — Ta musique, en vagues." width="100%" />

<br /><br />

<img src="./assets/wavy-logo-animated.gif" alt="Wavy Logo" width="88" />

# Wavy

**Ta musique, en vagues. Un lecteur audio desktop libre, rapide et translucide pour Windows, macOS et Linux.**

[![Plateformes](https://img.shields.io/badge/Plateformes-Windows%20%7C%20macOS%20%7C%20Linux-0a0c0a?style=for-the-badge)](#téléchargement)
[![Moteur](https://img.shields.io/badge/Cœur-100%25%20Rust-c8f7be?style=for-the-badge&labelColor=0a0c0a)](#pourquoi-wavy-)
[![Télécharger](https://img.shields.io/github/v/release/ac-zap/Monarch-Music?style=for-the-badge&color=c8f7be&labelColor=0a0c0a&label=Releases)](https://github.com/ac-zap/Monarch-Music/releases)

*Verre dépoli vert menthe & noir · Fond dynamique piloté par chaque pochette · Zéro compte obligatoire · Zéro télémétrie*

<br />

<img src="./assets/hero-preview.png" alt="Interface Wavy Desktop" width="100%" />

</div>

---

## Pourquoi Wavy ?

**Wavy** est un lecteur de musique desktop conçu pour ceux qui veulent **reprendre le contrôle de leur musique** : rapide, léger, sans publicité, sans pistage et utilisable à 100 % hors ligne comme en streaming libre.

- **Interface en verre translucide** : thème **vert menthe & noir** avec flou gaussien et fond ambiant qui s'adapte en douceur aux couleurs de chaque pochette.
- **Cœur 100 % Rust** : décodage bit-accurate, thread audio temps réel sans verrou ni coupure, recherche locale instantanée (`< 50 ms` sur 100 000 titres).
- **Respectueux de ta vie privée** : tes fichiers locaux ne quittent jamais ton appareil. Aucun compte requis, aucune télémétrie imposée.

---

## Fonctionnalités clés

### Moteur Audio Haute Fidélité
- **Formats supportés** : **MP3, FLAC, AAC/M4A, OGG/Vorbis, Opus, WAV** avec lecture sans coupure (*gapless*) et *crossfade* réglable.
- **Normalisation EBU R128 / ReplayGain** et courbe de volume perceptuelle.
- **Égaliseur 10 bandes** (`32 Hz` → `16 kHz`) avec préampli anti-clipping, **24 presets** (*Enhance, Genres, Accents*) et tes presets personnels.
- **Speed, Pitch & Reverb** : vitesse `0.5x – 2.0x`, transposition en demi-tons, **Key Lock** (préserve la tonalité), mode vinyle **Link speed to pitch**, presets (*Normal, Speed Up, Slowed, Nightcore*) et **Reverb stéréo FDN**.

<div align="center">
  <img src="./assets/audio-dsp.png" alt="Égaliseur 10 bandes et DSP Speed/Pitch/Reverb" width="92%" />
</div>

### Lecteur Plein Écran & Paroles Synchronisées
- **Shader WebGL2 fluide** piloté en temps réel par la palette de la pochette et le spectre audio à 60 fps.
- **3 modes de qualité visuelle** : *All effects*, *Balanced*, *Lite* (mise en pause automatique quand la fenêtre est masquée).
- **Paroles Canvas mot par mot / syllabe par syllabe** : compatible **LRC, Enhanced LRC, TTML, Richsync, tags embarqués et LRCLIB**, avec bords floutés, passages instrumentaux (`♪ instrumental`) et réglage de décalage (*Earlier / Later / Reset*).

<div align="center">
  <img src="./assets/fullscreen-lyrics.png" alt="Lecteur plein écran avec paroles synchronisées" width="92%" />
</div>

### Bibliothèque, Sources Libres & Intégrations
- **Glisser-déposer partout dans la fenêtre** pour importer tes fichiers locaux en parallèle.
- **Sources connectables** : fichiers locaux, **Subsonic / Navidrome / Jellyfin**, **Internet Archive**, **Jamendo**, **MusicBrainz**, plus **Magic Link** (`wavy://`, liens playlists Spotify / Apple Music / Deezer / SoundCloud / YouTube).
- **Intégrations système** : touches média (SMTC / MPRIS / MediaRemote), **Discord Rich Presence**, mini-lecteur flottant (*Overlay*), raccourcis globaux et 11 langues.

---

<div align="center">
  <img src="./assets/wavy-poster.png" alt="Wavy — Ta musique, en vagues" width="420" />
</div>

---

## Téléchargement

Les installateurs officiels (**Windows `.exe` / `.msi`**, **macOS `.dmg`**, **Linux `.AppImage` / `.deb`**) seront disponibles dans l'onglet **[Releases](https://github.com/ac-zap/Monarch-Music/releases)**.

<div align="center">
  <sub>Créé avec passion · <strong>Wavy</strong> — Ta musique, en vagues.</sub>
</div>
