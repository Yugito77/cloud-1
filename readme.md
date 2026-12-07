# Commandes:

### Docker:

- `docker compose up -d` -> *Créer et lancer tous les conteneurs en arrière-plan (-d).*

- `docker compose down` -> *Arrêter et supprimer les conteneurs. Les volumes (données) sont gardés. L'option '-v' rajoutée à la fin permet de supprimer aussi les volumes.*

- `docker compose ps` -> *Voir l'état des conteneurs.*

- `docker compose restart <Nom du container>` -> *Redémarrer un seul conteneur.*

- `docker compose config -q` -> *Vérifier la syntaxe du docker-compose.yml sans rien lancer.*

- `docker ps -a` -> *Afficher tous les conteneurs de la machine, même arrêtés.*

- `docker images` -> *Afficher les images téléchargées.*

### SSH et clés

- `ssh-keygen -t ed25519` -> *Créer une nouvelle paire de clés.*

- `ssh-keygen -R 192.168.56.10` -> *Oublier l'empreinte d'un serveur.*

- `cat ~/.ssh/id_ed25519.pub` -> *Afficher la clé publique.*

- `ssh <username>@<IP>` -> *Se connecter à un serveur (exit pour sortir).*

- `ssh <username>@<IP> "command"` -> *Lancer une seule commande sur le serveur, sans y rester.*

### Ansible

- `ansible-vault create group_vars/all/vault.yml` -> *Créer le fichier chiffré (demande un mot de passe, puis ouvre un éditeur).*

- `ansible-vault edit group_vars/all/vault.yml` -> *Modifier les secrets (déchiffre, ouvre l'éditeur, rechiffre).*

- `ansible-vault view group_vars/all/vault.yml` -> *Afficher les secrets sans les modifier.*

- `--ask-vault-pass` -> *A rajouter à la fin de chaque commande Ansible pour charger le Vault (si celui ci est configuré).*

- `ansible <servers group name in inventory.ini> -m ping --ask-vault-pass` -> *Vérifier qu'Ansible peut se connecter et lancer Python sur chaque serveur (réponse pong).*

- `ansible-playbook playbook.yml --ask-vault-pass` -> *Déployer tout les roles sur les servers spécifiques.*

- `ansible-playbook … --limit <server_name>` -> *Ne déploie que sur un serveur de l'inventaire.*

- `ansible-galaxy collection install <collection_name>` -> *Installer les collections nécessaires (community.general, community.docker)*

### Check server

- `sudo ufw status verbose` -> *Pare-feu actif, deny (incoming), seulement 22, 80 et 443 en ALLOW.*

- `curl -I http://<IP>` -> *Un port autorisé doit répondre (302 ou 200).*

- `curl --max-time 5 http://<IP>:5000` -> *Un port non autorisé doit échouer (timeout).*
---