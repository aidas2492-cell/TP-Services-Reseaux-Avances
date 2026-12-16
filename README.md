# Services Réseaux Avancés — Rapports de TP

**Licence 3 GLSI · Département Génie Informatique · ESP / UCAD · Année 2026-2027**
**Enseignant :** Dr GUEYE · **Étudiante :** Sokhna Aichatou SY

🌐 **Version web (portfolio) :** https://aidas2492-cell.github.io/TP-Services-Reseaux-Avances/

| N° | TP | Rapport | Contenu |
|----|----|---------|---------|
| 1 | Mise en place du protocole SSH | [PDF](TP1-SSH/Rapport_TP_SSH_POUYE_SY.pdf) | serveur OpenSSH, clés ED25519, tunnels HTTP et MariaDB |
| 2 | VNC et noVNC | [PDF](TP2-VNC-noVNC/Rapport_TP_VNC_noVNC_SY.pdf) | TigerVNC + XFCE, tunnel SSH, noVNC/websockify, services systemd |
| 3 | Serveur DHCP Kea | [PDF](TP3-DHCP-Kea/Rapport_TP_DHCP_Kea_SY.pdf) | réservation MAC, cycle DORA, baux dans MariaDB, API REST |
| 4 | Service DNS avec BIND9 | [PDF](TP4-DNS-BIND9/Rapport_TP_DNS_BIND9_SY.pdf) | cache et ACL, zone directe et inverse, tests depuis Windows |
| 4 bis | Exercice DNS complet groupe56.lab | [PDF](TP4-Exercice-groupe56/Rapport_TP4_Exercice_DNS_groupe56_SY.pdf) | primaire/secondaire, zone inverse, Kea, TSIG, ufw, journaux |

## Organisation

```
TP-Services-Reseaux-Avances/
├── README.md        ← cette page
├── index.html       ← portfolio (GitHub Pages)
├── TP1-SSH/         ← rapport
├── TP2-VNC-noVNC/   ← rapport, captures/, config/
├── TP3-DHCP-Kea/    ← rapport, captures/, config/
├── TP4-DNS-BIND9/   ← rapport, captures/, config/ (zones DNS)
└── TP4-Exercice-groupe56/ ← rapport, captures/, config/ns1, ns2, client1
```

## Environnement

- Hôte : PC Windows 11 avec VirtualBox
- Serveur : `ubuntu-serveur` (Ubuntu 24.04.5 LTS)
- Client Linux : `ubuntu-serveur2` (Ubuntu)

> Conformément aux consignes, aucun mot de passe n'est publié : dans les fichiers de configuration, les rapports et les captures, ils sont remplacés par `********`.
