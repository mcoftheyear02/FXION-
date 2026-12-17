# Spécifications du Kernel CrossHDMIPCI (EVGA GT 710 Mod)

## Architecture Globale
- **Carte Cible** : EVGA GT 710 (PCB HDMI 4K Module)
- **Quantification** : IQ2SX (2-bit Super-Extended) pour le cache tampon, ISO IQ4_NL pour le stockage persistant.
- **Liaison CPU-GPU** : PCIe Lane 2 dédié (isolé du Lane 0/1 pour le display primaire).
- **Liaison NVMe** : NVMe L4 Way Link (4 voies virtuelles sur le bus GPU).
- **Pont HDMI** : `CrossHDMIPCI Bridge` permettant le rendu direct depuis le HDMI Onboard vers la VRAM de la GT 710.

## Flux de Données (Data Path)

1. **Ingestion CPU** :
   - Les données arrivent via RJ45 ou Bus Système.
   - Compression immédiate en **IQ2SX** (ratio 4:1) dans le buffer PCIe Lane 2.

2. **Traitement GPU (Kernel Virtuel)** :
   - Décompression IQ2SX -> Texture Engine.
   - Rendu Hybride : Fusion des textures Onboard (iGPU) et Discrète (GT 710).
   - Encodage de sortie en **ISO IQ4_NL** (Non-Linear 4-bit) pour le stockage NVMe.

3. **Stockage NVMe L4 Way** :
   - 4 canaux logiques écrits directement dans la VRAM mappée en NVMe.
   - Latence réduite par bypass du contrôleur SATA traditionnel.

4. **Sortie HDMI Bridge** :
   - Le signal HDMI Onboard est capturé, compressé en IQ2SX, transféré via PCIe, décompressé dans la VRAM GT 710, et ressorti via le port HDMI 4K de la carte.
   - Synchronisation verticale forcée entre Onboard et Card.

## Spécifications des Formats

| Format | Bits/Pixel | Usage | Vitesse Est. |
|--------|------------|-------|--------------|
| IQ2SX  | 2.0        | Cache Tampon / Transit PCIe | 64 GB/s (équivalent) |
| IQ4_NL | 4.0        | Stockage NVMe / Archive | 32 GB/s |
| Raw    | 32.0       | Rendu Final HDMI 4K | 12 Gbps |

## Fonctionnalités Spéciales
- **CrossHDMIPCI** : Bascule automatique du signal vidéo du port mère vers le port GT 710 sans copie CPU.
- **Virtual Kernel** : Gestionnaire de contexte unifié pour les shaders onboard et discrets.
