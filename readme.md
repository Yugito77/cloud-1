La nuance : WordPress-fpm ne parle pas « web »

Un navigateur parle HTTP. Le conteneur phpMyAdmin contient son propre serveur web (Apache) : il comprend le HTTP, donc Nginx peut lui faire suivre la requête telle quelle.

Le conteneur WordPress que tu as choisi (fpm) ne contient pas de serveur web. Il ne contient que PHP-FPM, un programme qui sait seulement exécuter des fichiers PHP. Il ne comprend pas le HTTP, il parle un autre langage appelé FastCGI. Nginx doit donc jouer l'interprète :

Il reçoit la requête HTTP du visiteur.
Il la traduit en FastCGI : « exécute le fichier /var/www/html/index.php avec ces paramètres ».
PHP-FPM exécute le code, fabrique la page HTML et la renvoie.
Nginx la renvoie au visiteur en HTTP.

C'est ça, « transmettre les pages PHP ».

Et pour les images, le CSS et le JavaScript, il n'y a rien à exécuter : ce sont des fichiers à envoyer tels quels. Nginx les lit lui-même dans le volume, sans déranger PHP. C'est pour ça qu'il partage le volume wp_data (en lecture seule).

Une image pour s'en souvenir : un restaurant.

Nginx est le serveur en salle. Il prend toutes les commandes.
Une carafe d'eau ou du pain (fichiers statiques), il les apporte lui-même.
Un plat à cuisiner (page PHP), il passe un bon en cuisine. Le cuisinier (PHP-FPM) ne parle jamais aux clients, il lit seulement les bons (FastCGI).
Si le client veut le restaurant d'à côté (phpMyAdmin), qui a son propre serveur (Apache), Nginx l'y accompagne et transmet la commande telle quelle (proxy_pass).
Les 4 types de visites, en pratique
Le visiteur demande…	Ce que fait Nginx	Bloc de config utilisé
/wp-content/uploads/chat.jpg	Trouve le fichier dans le volume et l'envoie lui-même	location /
/a-propos/ (une page du site)	Ce n'est pas un vrai fichier, donc il le fait passer par index.php, qu'il envoie à PHP-FPM	location / puis location ~ \.php$
/wp-login.php	Fichier PHP, envoyé directement à PHP-FPM	location ~ \.php$
/phpmyadmin/	Fait suivre la requête HTTP au conteneur phpMyAdmin	location ^~ /phpmyadmin/
Le fichier de config, bloc par bloc

L'en-tête

listen 80; : Nginx écoute sur le port 80, dans le conteneur.
server_name _; : il accepte n'importe quel nom de domaine. On mettra ton vrai nom au jour 5.
root /var/www/html; : le dossier où chercher les fichiers, c'est-à-dire le volume WordPress.
index index.php; : si on demande un dossier (comme /), il cherche index.php dedans.
client_max_body_size 64M; : la taille maximale d'un envoi, pour pouvoir mettre des images sur ton blog.

Les blocs location : « si l'adresse ressemble à ça, fais ceci »

Nginx choisit un bloc selon cet ordre de priorité :

location = … : correspondance exacte.
location ^~ … : « commence par… », et on s'arrête là.
location ~ … : expression régulière (un motif, comme « finit par .php »).
location / : tout le reste.

Avec cet ordre, chaque bloc s'explique :

location = /phpmyadmin : si quelqu'un tape /phpmyadmin sans slash final, on le redirige vers /phpmyadmin/. C'est juste du confort.
location ^~ /phpmyadmin/ : tout ce qui commence par /phpmyadmin/ part vers phpMyAdmin.
Le ^~ est crucial. Sans lui, /phpmyadmin/index.php finit par .php, donc le bloc PHP (priorité 3) le capterait et l'enverrait à WordPress, qui ne connaît pas ce fichier.
proxy_pass http://phpmyadmin:80/; : « fais suivre à phpMyAdmin ». Le / final retire /phpmyadmin de l'adresse, car phpMyAdmin s'attend à être à la racine.
Les proxy_set_header transmettent des infos sur le vrai visiteur (son adresse IP, HTTP ou HTTPS). Sinon, phpMyAdmin croirait que tout vient de Nginx.
location / et try_files $uri $uri/ /index.php?$args; : « cherche d'abord un fichier de ce nom, puis un dossier, et sinon donne la demande à index.php ». C'est grâce à ça que des adresses comme /a-propos/ marchent : WordPress reçoit la demande et trouve tout seul la bonne page.
location ~ \.php$ : tout ce qui finit par .php va à PHP-FPM.
try_files $uri =404; : si le fichier PHP n'existe pas, on renvoie une erreur 404 au lieu de déranger PHP. C'est une petite sécurité.
fastcgi_pass wordpress:9000; : « envoie à PHP-FPM ». wordpress est le nom du conteneur, que Docker traduit en adresse sur le réseau privé, et 9000 est le port de PHP-FPM.
include fastcgi_params; : charge les paramètres standards (méthode, adresse demandée…).
SCRIPT_FILENAME : dit à PHP quel fichier exécuter, par exemple /var/www/html/index.php. Ça marche parce que le volume est monté au même endroit dans les deux conteneurs.
fastcgi_split_path_info et PATH_INFO : gèrent des adresses rares comme /index.php/quelque-chose. C'est un détail, tu peux le présenter comme la config standard.
location ~ /\. : bloque tout fichier caché (.htaccess, .git…). C'est une sécurité, pour qu'on ne puisse pas lire des fichiers sensibles.
Si on te pose la question en soutenance

« Nginx est le seul point d'entrée. Il sert lui-même les fichiers statiques, transmet les fichiers PHP à WordPress-fpm via FastCGI parce que PHP-FPM n'est pas un serveur web, et fait du reverse proxy HTTP vers phpMyAdmin. Ça permet un seul port ouvert, un seul endroit pour gérer le HTTPS, et un vrai processus par conteneur. »



docker compose down
docker compose ps        # ne doit plus rien afficher
docker compose up -d