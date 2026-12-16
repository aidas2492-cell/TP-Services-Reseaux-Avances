# TP4 – Exercice DNS complet : groupe56.lab

Réseau host-only `192.168.56.0/24`, domaine `groupe56.lab`.

| Machine | Adresse | VM |
|---|---|---|
| ns1 (primaire) | 192.168.56.10 | ubuntu-serveur |
| dhcp (Kea) | 192.168.56.5 | ubuntu-serveur |
| srv-web (SSH + noVNC) | 192.168.56.20 | ubuntu-serveur |
| ns2 (secondaire) | 192.168.56.11 | ubuntu-serveur2 |
| client1 (DHCP) | 192.168.56.50 | client1 |

- `config/ns1/` : named.conf.options, named.conf.local, db.groupe56.lab, db.inv, kea-dhcp4.conf, netplan
- `config/ns2/` : named.conf.options, named.conf.local (zones esclaves + TSIG), netplan
- `config/client1/` : netplan (DHCP + use-domains)
- `captures/` : preuves de chaque étape

La clé TSIG (`/etc/bind/transfert.key`) et le mot de passe de la base Kea ne sont **pas** publiés (`********`).
