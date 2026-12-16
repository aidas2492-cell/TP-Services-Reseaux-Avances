# TP 3 — Déploiement d'un serveur DHCP Kea

📄 **Rapport : [Rapport_TP_DHCP_Kea_SY.pdf](Rapport_TP_DHCP_Kea_SY.pdf)**

1. Réseau interne VirtualBox isolé (`intnet`), serveur en `192.168.10.1/24`
2. **Kea 2.4.1** : pool `192.168.10.100-200`, options, **réservation par MAC** (`192.168.10.50`)
3. Observation du cycle **DORA** avec `tcpdump`
4. Baux stockés dans **MariaDB** (`kea-admin db-init`, table `lease4`)
5. Interrogation des baux par l'**API REST** (`kea-ctrl-agent`, `lease4-get-all`)

| Dossier | Contenu |
|---------|---------|
| [`config/`](config/) | `kea-dhcp4.conf` (version finale MySQL + API), `60-intnet.yaml` (netplan) |
| [`captures/`](captures/) | captures d'écran utilisées dans le rapport |
