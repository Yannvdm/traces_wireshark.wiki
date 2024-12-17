# Fonctionnement du système de réception et d'envoi du mail

## Explications avec schéma
![image](https://github.com/user-attachments/assets/20ad1655-feb4-487f-9a06-c5f25c221782)
> Schéma extrait du cours Mail 3.4 VDS : https://vvandenschrieck.github.io/syllabus-admin-I/3-couche-applicative/3.4.%20Le%20service%20Mail.html

## Etapes du transfert du mail :

### Etape 1
- Alice voulant transférer avec son adresse mail alice@a.net vers son ami Bob qui a comme adresse mail bob@b.net, envoie un mail vers celui-ci. L'envoie du mail utilise le protocole SMTP

### Etape 2
- Son mail passe d'abord par son serveur MX de a.net qui va faire une requête au serveur DNS pour pouvoir résoudre le domaine b.net de l'adresse de bob afin de trouver son serveur correspondant

### Etape 3
- Après avoir trouvé l'adresse du serveur mx b.net, le serveur MX d'Alice envoie en SMTP le mail au serveur MX b.net

### Etape 4
- Le serveur MX b.net met le mail dans la mailbox de Bob, le mail y est donc stocké

### Etape 5
- Pour consulter le mail, Bob utilise un client messagerie qui utilise le protocole IMAP pour aller chercher dans la mailbox et peut lire le mail

# Analyse de traces

# SMTP

![image](https://github.com/user-attachments/assets/56483139-5c46-4479-ad03-161f0cf01c70)
> Source : https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/smtp.pcap

## Analyse des étapes de l'échange

Nous pouvons voir dans cette trace des échanges entre une adresse source `10.10.1.4` et un serveur web comme adresse de destination `74.53.140.153` avec le port ouvert 25

## 1. Handshake TCP

### SYN, SYN-ACK et ACK :

- La connexion TCP est établie entre le client (10.10.1.4) et le serveur SMTP (74.53.140.153).
- Visible dans les lignes 3 à 5.

## 2. Établissement de la session SMTP

- Réponse 220 : Le serveur SMTP accueille la connexion avec le message d'introduction "220 xc90.websitewelcome.com" (ligne 6).
- Commande EHLO : Le client envoie la commande EHLO pour initier la session (ligne 7).
- Réponse 250 OK : Le serveur confirme l'initialisation et présente les options disponibles comme PIPELINING et AUTH LOGIN (ligne 8).

## 3. Authentification SMTP et envoi du mail

### Authentification :

- AUTH LOGIN : Le client s'authentifie sur le serveur SMTP avec un nom d'utilisateur et un mot de passe encodés en Base64.
- Lignes : 9 à 16.

### Identification de l'expéditeur et du destinataire :

- MAIL FROM : Le client identifie l'expéditeur (ligne 17).
- RCPT TO : Le destinataire est spécifié (ligne 18).

### Transmission du contenu du mail :

- Commande DATA : Le client envoie le contenu de l'e-mail (lignes 20 à 22).
- Le serveur SMTP accepte le message et confirme par la réponse "250 OK" (ligne 23).

## 4. Erreurs ICMP et retransmissions TCP

- ICMP Destination Unreachable : La trace montre des erreurs ICMP indiquant que certains paquets étaient trop volumineux pour le réseau.
- Lignes 26 à 29 : Les paquets SMTP sont fragmentés et une retransmission est nécessaire.

- Retransmissions TCP : Lignes 31 à 36 montrent les rétentatives TCP pour assurer la livraison des segments.

## 5. Fermeture de la session SMTP

- Commande QUIT : Le client envoie la commande QUIT pour terminer proprement la session SMTP (ligne 56).
- Réponse 221 : Le serveur confirme la fermeture avec "221 xc90.websitewelcome.com closing connection".

## 6. Fermeture de la connexion TCP
Lignes : 57 à 59.
- Le serveur SMTP et le client ferment la connexion TCP grâce à l'échange des flags FIN et ACK.

# Pourquoi TCP ?
Le Protocole TCP assure la fiabilité des informations, il est idéal pour le transfert des e-mails car il garantit la livraison des données dans l'ordre correct. Il n'y a pas besoin de la rapidité de UDP, la vérification des données est plus importante

# IMAP
![image](https://github.com/user-attachments/assets/981ba4f4-f0d4-4e01-9856-d5557cae191a)
> Source : cours 3.4 mail VDS : https://wiki.wireshark.org/uploads/__moin_import__/attachments/SampleCaptures/imap.cap

Nous pouvons voir dans cette trace des échanges entre une adresse source `131.151.32.21` et un serveur web comme adresse de destination `131.151.37.122`

## 1. Handshake TCP

### SYN, SYN-ACK et ACK :

- La connexion TCP est établie entre le client (131.151.32.21) et le serveur IMAP (131.151.37.122) avec le port 143.
- Visible dans les lignes 1 à 3.

## 2. Établissement de la session IMAP

### Message d'accueil du serveur :

- Le serveur IMAP répond avec " OK IMAP4rev1 server ready"* (ligne 5).

### Commande CAPABILITY :

- Le client demande les fonctionnalités disponibles sur le serveur (ligne 6).
- Le serveur répond avec "CAPABILITY completed" (ligne 7).

## 3. Authentification et sélection de la boîte de réception

### Authentification :

- Le client envoie la commande LOGIN pour s'authentifier sur le serveur avec un identifiant et un mot de passe (ligne 8).
- Le serveur valide la connexion avec "OK LOGIN completed" (ligne 9).

### Sélection de la boîte mail :

- Le client utilise la commande SELECT INBOX pour accéder à sa boîte de réception (ligne 12).
- Le serveur confirme avec les informations relatives aux e-mails présents (ligne 13).

## 4. Récupération des e-mails

### Commande FETCH :

- Le client demande à récupérer les e-mails avec la commande FETCH (ligne 14).
- Le serveur répond en renvoyant les champs d'entête des e-mails, tels que FROM, SUBJECT, DATE, et BODY (lignes 15 à 24).
### Réception des messages :

- Les messages affichent les expéditeurs et objets des e-mails (ligne 24 à 34), montrant les e-mails récupérés.

## 5. Commande NOOP et maintien de la session

- Le client utilise la commande NOOP pour maintenir la session active sans effectuer d'action.
- Le serveur confirme avec "OK NOOP completed" (visible à plusieurs reprises, lignes 36 à 50).

## 6. Fermeture de la session IMAP

### Commande LOGOUT :

- Le client envoie la commande LOGOUT pour terminer la session IMAP.
- Le serveur répond par un message de confirmation et ferme la session.

### Fermeture TCP :

- La connexion TCP est terminée par un échange des flags FIN et ACK.