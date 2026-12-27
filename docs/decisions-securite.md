# Décisions de sécurité

- Utilisateurs vers Internet, tous les ports : les utilisateurs ont besoin d'Internet pour travailler. Pour simplifier le lab, tous les ports sont ouverts ; en production, je limiterais la sortie aux ports web et au DNS.

- Utilisateurs vers Serveurs, TCP 443 : les utilisateurs accèdent aux pages hébergées sur le serveur uniquement en HTTPS, car le HTTP n'est pas chiffré.

- Utilisateurs vers Gestion, tous les ports : bloqué pour protéger l'administration. Aucun poste utilisateur ne doit pouvoir atteindre les outils qui configurent le pare-feu et les serveurs.

- Serveurs vers Internet, TCP 80 et 443 : les serveurs téléchargent leurs mises à jour. Le HTTP reste autorisé, car certains dépôts y répondent encore avant de rediriger vers le HTTPS.

- Serveurs vers Internet, UDP 53 : les serveurs doivent traduire le nom des dépôts en adresse IP, ce qui passe par le DNS.

- Serveurs vers Utilisateurs, tous les ports : bloqué. Si un serveur est compromis, l'attaquant ne peut pas rebondir vers les postes. Les réponses aux demandes des utilisateurs reviennent quand même, car le pare-feu suit les connexions déjà ouvertes.

- Gestion vers Serveurs, TCP 22 : seul le réseau de gestion peut se connecter en SSH aux serveurs, et uniquement depuis le poste d'administration adm01.

- Tout vers Tout, tous les ports : règle par défaut. Tout flux qui n'est pas explicitement autorisé est bloqué, pour qu'un oubli ne laisse jamais passer du trafic.