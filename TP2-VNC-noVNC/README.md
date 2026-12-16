# TP 2 — Configuration et utilisation de VNC et noVNC

📄 **Rapport : [Rapport_TP_VNC_noVNC_SY.pdf](Rapport_TP_VNC_noVNC_SY.pdf)**

Accès au bureau graphique d'un serveur Ubuntu à distance :

1. Serveur **TigerVNC** + bureau **XFCE** (affichage `:1`, port 5901)
2. Connexion depuis Windows avec **TigerVNC Viewer**
3. Sécurisation par **tunnel SSH** (`ssh -L 5901:localhost:5901`)
4. **noVNC + websockify** : le bureau dans le navigateur (port 6080), puis à travers un tunnel SSH
5. Démarrage automatique avec **systemd** (`tigervncserver@:1`, `novnc`)

| Dossier | Contenu |
|---------|---------|
| [`config/`](config/) | `xstartup`, `vnc-config` (~/.vnc/config), `novnc.service` |
| [`captures/`](captures/) | captures d'écran utilisées dans le rapport |
