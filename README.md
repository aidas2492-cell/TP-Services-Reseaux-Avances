# Services Réseaux Avancés — Rapports de TP

**Licence 3 GLSI · Département Génie Informatique · ESP / UCAD · Année 2026-2027**
**Enseignant :** Dr GUEYE · **Étudiante :** Sokhna Aichatou SY

🌐 **Version web (portfolio) :** https://aidas2492-cell.github.io/TP-Services-Reseaux-Avances/

| N° | TP | Rapport | Contenu |
|----|----|---------|---------|
| 1 | Mise en place du protocole SSH | [PDF](TP1-SSH/Rapport_TP_SSH_POUYE_SY.pdf) | serveur OpenSSH, clés ED25519, tunnels HTTP et MariaDB |
| 2 | VNC et noVNC | [PDF](TP2-VNC-noVNC/Rapport_TP_VNC_noVNC_SY.pdf) | TigerVNC + XFCE, tunnel SSH, noVNC/websockify, services systemd |
| 3 | Serveur DHCP Kea | [PDF](TP3-DHCP-Kea/Rapport_TP_DHCP_Kea_SY.pdf) | réservation MAC, cycle DORA, baux dans MariaDB, API REST |

## Organisation

```
TP-Services-Reseaux-Avances/
├── README.md        ← cette page
├── index.html       ← portfolio (GitHub Pages)
├── TP1-SSH/         ← rapport
├── TP2-VNC-noVNC/   ← rapport, captures/, config/
└── TP3-DHCP-Kea/    ← rapport, captures/, config/
```

## Environnement

- Hôte : PC Windows 11 avec VirtualBox
- Serveur : `ubuntu-serveur` (Ubuntu 24.04.5 LTS)
- Client Linux : `ubuntu-serveur2` (Ubuntu)

> Les mots de passe visibles dans les fichiers de configuration (`passe123`…) sont des mots de passe de laboratoire, utilisés uniquement dans des machines virtuelles de test.
