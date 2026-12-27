# Matrice de flux

| Source | Destination | Port | Action |
|---|---|---|---|
| Utilisateurs | Internet | Tous | Autoriser |
| Utilisateurs | Serveurs | TCP 443 | Autoriser |
| Utilisateurs | Gestion | Tous | Bloquer |
| Serveurs | Internet | TCP 80, 443 | Autoriser |
| Serveurs | Internet | UDP 53 | Autoriser |
| Serveurs | Utilisateurs | Tous | Bloquer |
| Gestion | Serveurs | TCP 22 | Autoriser |
| Tout | Tout | Tous | Bloquer |