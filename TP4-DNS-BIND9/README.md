# TP 4 — Service DNS avec BIND9

📄 **Rapport : [Rapport_TP_DNS_BIND9_SY.pdf](Rapport_TP_DNS_BIND9_SY.pdf)**

1. Installation de **BIND9** sur Ubuntu 24.04 (`named`)
2. **Cache récursif** avec redirecteurs (8.8.8.8, 1.1.1.1) et **ACL** limitée au LAN (requête hors LAN : `REFUSED`)
3. **Zone directe** `glsi.local` : SOA, NS, A, CNAME, MX — réponses avec le drapeau `aa`
4. **Zone inverse** `1.168.192.in-addr.arpa` : PTR
5. Mise à jour des adresses avec incrémentation du **serial**
6. Tests depuis le client **Windows** (`nslookup` direct et inverse)

| Dossier | Contenu |
|---------|---------|
| [`config/`](config/) | `named.conf.options`, `named.conf.local`, zones `db.glsi` et `db.inv` |
| [`captures/`](captures/) | captures d'écran utilisées dans le rapport |
