# Tests du pare-feu

| Test | Depuis | Commande | Résultat attendu | Résultat obtenu |
|---|---|---|---|---|
| Accès Internet | cli01 | ping -c 3 1.1.1.1 | Autorisé | Réussi |
| Accès Internet | srv01 | ping -c 3 1.1.1.1 | Autorisé | Réussi |