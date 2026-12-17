# Architecture: Optane GPU NVMe avec Cache Quantifié IQ2SX

## Vue d'ensemble
Cette architecture définit le plus petit système Optane GPU NVMe au monde, utilisant 
une quantification IQ2SX (2-bit Indexed Quantization Super Extended) comme couche de 
cache tampon entre les interfaces HDMI, RJ45 et PCIe x16.

## Spécifications Techniques

### 1. Module de Quantification IQ2SX
- **Format**: 2-bit indexed quantization avec table de codes étendue
- **Précision**: 0.25 pas de quantification
- **Table de codes**: 4 entrées principales + 64 entrées secondaires
- **Compression**: Ratio 16:1 par rapport à FP32

### 2. Topologie des Interconnexions

```
┌─────────────────────────────────────────────────────────────┐
│                    OPTANE GPU NVMe CORE                     │
│  ┌───────────────────────────────────────────────────────┐  │
│  │           Cache Tampon IQ2SX (256MB)                  │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐            │  │
│  │  │  HDMI    │  │   RJ45   │  │  PCIe x16│            │  │
│  │  │  Buffer  │  │  Buffer  │  │  Buffer  │            │  │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘            │  │
│  │       └─────────────┼─────────────┘                   │  │
│  │                     ▼                                 │  │
│  │          ┌─────────────────────┐                      │  │
│  │          │  IQ2SX Quantizer    │                      │  │
│  │          │  - Encode: FP32→Q2  │                      │  │
│  │          │  - Decode: Q2→FP32  │                      │  │
│  │          └─────────────────────┘                      │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 3. Interfaces

#### HDMI Onboard
- **Bande passante**: 48 Gbps (HDMI 2.1)
- **Usage**: Sortie vidéo + retour de données telemetry
- **Buffer IQ2SX**: 64MB dédié

#### Net RJ45
- **Bande passante**: 10 Gbps Ethernet
- **Usage**: Communication réseau + stratum mining
- **Buffer IQ2SX**: 64MB dédié

#### PCIe x16 Link
- **Bande passante**: 32 GB/s (PCIe 4.0 x16)
- **Usage**: Liaison principale CPU-GPU + DMA
- **Buffer IQ2SX**: 128MB dédié

### 4. Caractéristiques Physiques
- **Dimensions**: 30mm x 20mm x 5mm (plus petit module Optane GPU)
- **Consommation**: 15W TDP
- **Mémoire NVMe**: 512GB 3D XPoint
- **Contrôleur**: FPGA custom avec accélération IQ2SX

### 5. Flux de Données

1. **Entrée HDMI/RJ45/PCIe** → Buffer temporaire FP32
2. **Quantification** → Conversion FP32 → IQ2SX (2-bit)
3. **Stockage Cache** → Mémoire Optane NVMe compressée
4. **Déquantification** → Conversion IQ2SX → FP32
5. **Sortie** → Interface cible

### 6. Avantages
- Réduction de la bande passante mémoire par 8x
- Latence réduite grâce au cache L0 IQ2SX
- Efficacité énergétique améliorée
- Footprint physique minimal

## Implémentation Logicielle

Voir `optane_gpu_iq2sx.py` pour l'implémentation du moteur de quantification
et de gestion du cache tampon.
