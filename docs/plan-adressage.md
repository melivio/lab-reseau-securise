# Plan d'adressage

| Réseau | Rôle | Sous-réseau | Passerelle | Plage DHCP | Machines fixes |
|---|---|---|---|---|---|
| WAN | Accès Internet | Automatique (NAT UTM) | Fournie par UTM | Aucune | fw01 |
| USERS | Postes utilisateurs | 10.10.10.0/24 | 10.10.10.1 | 10.10.10.100 à 10.10.10.199 | cli01 : 10.10.10.50 |
| SERVERS | Serveurs | 10.10.20.0/24 | 10.10.20.1 | Aucune | srv01 : 10.10.20.10 |
| MGMT | Administration | 10.10.99.0/24 | 10.10.99.1 | Aucune | adm01 : 10.10.99.10 |