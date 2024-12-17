# Analyse Traces HTTP

## HTTP 1.1
Site de test : http://www.testingmcafeesites.com

![image](https://github.com/user-attachments/assets/0846ba3a-2d63-4aec-b5cb-91da57b6d342)

Sur cette capture de trace http1.1 on peut identifier l'adresse source `192.168.0.221` qui est mon PC, l'adresse de destination `18.236.36.28` qui est l'adresse du serveur web
### 1ère trame
On peut voir dans un premier temps le client (PC) fait une demande GET pour obtenir la ressource de la page d'accueil
![image](https://github.com/user-attachments/assets/c2e86c3c-b8c2-4e4e-85bf-c147f47f08c6)

<table><thead><tr><th><strong>Champ</strong></th><th><strong>Description</strong></th><th><strong>Valeur dans la trace</strong></th></tr></thead><tbody><tr><td><strong>Méthode</strong></td><td>Type de requête HTTP.</td><td><code>GET</code></td></tr><tr><td><strong>URI</strong></td><td>Ressource demandée.</td><td><code>/</code></td></tr><tr><td><strong>Version</strong></td><td>Version du protocole.</td><td><code>HTTP/1.1</code></td></tr><tr><td><strong>Host</strong></td><td>Hôte cible.</td><td><code>18.236.36.28</code></td></tr><tr><td><strong>User-Agent</strong></td><td>Identification du client.</td><td>Navigateur ou autre logiciel</td></tr></tbody></table>

### 2ème trame
Le serveur répond avec le code `200 OK` après avoir recu la demande sur son port 80, ce qui signifie que que la requête du client est valide et le serveur renvoie la page d'accueil. La taille de la réponse avec la page html fait 28634 bytes et on peut voir a l'intérieur que il y a bien une page html

![image](https://github.com/user-attachments/assets/2d36a570-6af7-43ce-8377-cccc45d003ac)
![image](https://github.com/user-attachments/assets/cfda7919-09db-40e5-b56e-a9a7340eaa7b)

<table><thead><tr><th><strong>Champ</strong></th><th><strong>Description</strong></th><th><strong>Valeur dans la trace</strong></th></tr></thead><tbody><tr><td><strong>Statut</strong></td><td>Code de réponse.</td><td><code>200 OK</code></td></tr><tr><td><strong>Content-Type</strong></td><td>Type de contenu renvoyé.</td><td><code>text/html</code></td></tr><tr><td><strong>Content-Length</strong></td><td>Taille du contenu en octets.</td><td><code>1370</code></td></tr></tbody></table>

### 3ème trame
Idem que la première trame mais demande un ressource plus spécifique, ici une icone `favicon.ico`

![image](https://github.com/user-attachments/assets/a75f8dbb-9bac-453c-ab92-5032f174cad1)

### 4ème trame

Nous pouvons voir la réponse du serveur qui ne trouve pas la ressource demandée, code `404 not found` la ressource n'existe pas

![image](https://github.com/user-attachments/assets/3a867ea8-0191-4e24-8b62-1aeed97f8860)


## HTTP 2
Trace exemple du site wireshark https://wiki.wireshark.org/http2
![image](https://github.com/user-attachments/assets/19779650-6a1a-44e2-8b26-1ea1d3427e2f)

Dans cette trace on voit l'adresse client `10.9.0.2` et l'adresse du web serveur comme adresse de destination `139.162.123.134`

### 1ère trame
Le client commence avec une requête GET HTTP 1.1 pour la ressource robots.txt mais demande au serveur en meme temps de passer à HTTP2 avec un `Upgrade :h2c\r\n`

![image](https://github.com/user-attachments/assets/4bc77643-1dbc-4309-bfef-0f29a193e2e0)

### 2ème trame

Le serveur accepte la négociation pour passer à HTTP/2 avec une réponse 101 Switching Protocols. Le serveur envoie ensuite un frame SETTINGS pour établir les paramètres de connexion.

<table><thead><tr><th><strong>Champ</strong></th><th><strong>Description</strong></th><th><strong>Valeur dans la trace</strong></th></tr></thead><tbody><tr><td><strong>Statut</strong></td><td>Confirmation de changement de protocole.</td><td><code>101 Switching Protocols</code></td></tr><tr><td><strong>SETTINGS[0]</strong></td><td>Configuration initiale d’HTTP/2.</td><td>Frame initial envoyée par le serveur.</td></tr></tbody></table>

### 3ème trame

Le client envoie une frame magic pour confirmer le passage à HTTP2 avec le serveur

![image](https://github.com/user-attachments/assets/ae9955ef-f450-48d4-9054-2ce2919bfdca)

### 4ème, 5ème, 9ème trames

Ces trames servent à définir les paramètres de la connexion comme la taille maximale de fenêtre et de trames pour que le client et le serveur soit en accord

![image](https://github.com/user-attachments/assets/a7261a7b-b274-4427-9fce-11b1b113f2da)

### 6ème trame

Là nous voyons la réponse du serveur a la demande initiale du client, il renvoie la ressource text/plain avec le code `200 OK` pour signaler le bon traitement de la requête et envoie la ressource

<table><thead><tr><th><strong>Frame</strong></th><th><strong>Description</strong></th><th><strong>Valeur dans la trace</strong></th></tr></thead><tbody><tr><td><strong>HEADERS</strong></td><td>Contient les en-têtes HTTP.</td><td><code>200 OK</code></td></tr><tr><td><strong>DATA</strong></td><td>Contenu de la ressource demandée.</td><td>Type : <code>text/plain</code></td></tr><tr><td><strong>Stream ID</strong></td><td>Identifiant de la requête/stream.</td><td><code>1</code></td></tr></tbody></table>

### 7ème trame

Avec le `WINDOW_UPDATE[0]` Le client ajuste les fenêtres de débit pour la connexion HTTP/2 afin de réguler les données reçues. Elle passe à 1073741762

![image](https://github.com/user-attachments/assets/978832c3-11bd-4954-abf8-d57f92c66fe4)

### 8ème trame

Le client effectue une seconde requete GET a vers la ressource `/humans.txt`

### 10ème trame

Le serveur renvoie une réponse erreur `404 Not Found`, le serveur n'a pas pu trouver la ressource demandée

![image](https://github.com/user-attachments/assets/6e4ffe72-f741-4893-acbe-60168b2c34bb)

<table><thead><tr><th><strong>Frame</strong></th><th><strong>Description</strong></th><th><strong>Valeur dans la trace</strong></th></tr></thead><tbody><tr><td><strong>HEADERS</strong></td><td>En-têtes HTTP de réponse.</td><td><code>404 Not Found</code></td></tr><tr><td><strong>DATA</strong></td><td>Aucun contenu renvoyé.</td><td>Not found</td></tr><tr><td><strong>Stream ID</strong></td><td>Identifiant de la requête/stream.</td><td><code>3</code></td></tr></tbody></table>

## 1.5. Protocole transport utilisé et ports
Protocole : TCP (Transmission Control Protocol).
Numéros de port :
- Source : Port aléatoire sur le client (10.9.0.2).
- Destination : Port 80, utilisé pour HTTP/2.

HTTP/2 repose sur TCP pour fournir un transport fiable. Cela garantit la confidentialité, l'intégrité et la performance grâce à une connexion sécurisée et multiplexée.

# Différences entre HTTP1.1 et HTTP2

<table><thead><tr><th><strong>Aspect</strong></th><th><strong>HTTP/1.1</strong></th><th><strong>HTTP/2</strong></th></tr></thead><tbody><tr><td><strong>Connexion</strong></td><td>Une connexion par requête/réponse.</td><td>Une connexion unique multiplexée.</td></tr><tr><td><strong>Format des messages</strong></td><td>Texte brut.</td><td>Format binaire.</td></tr><tr><td><strong>Compression</strong></td><td>Aucune.</td><td>Compression HPACK pour les en-têtes.</td></tr><tr><td><strong>Performance</strong></td><td>Moins efficace, latence plus élevée.</td><td>Plus rapide grâce au multiplexage.</td></tr></tbody></table>

### Dans une trace HTTP/2 :

- Les frames SETTINGS, HEADERS, et DATA remplacent les champs textuels.
- Le multiplexage est visible lorsque plusieurs requêtes sont gérées simultanément sans ouvrir plusieurs connexions TCP.

En comparant les deux traces :

- HTTP/2 utilise moins de connexions TCP.
- La latence est réduite car plusieurs ressources sont envoyées simultanément.






