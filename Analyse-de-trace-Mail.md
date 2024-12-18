# Analyse des traces Wiresshark

**Je commence par capturer les échanges entre le `switch `et le `serveur mail`.**

### Exécution de la commande **`telnet mail.woodytoys.lab 25`** : 

![image](https://github.com/user-attachments/assets/69ccbb7c-9c5f-40b8-9492-f6b2c27893b8)

**Trace 1 :**

![image](https://github.com/user-attachments/assets/31aa7e21-55c2-40c7-8a19-b06adeaa3251)

### Exécution de la commande **`telnet mail.woodytoys.lab 143`** : 

![image](https://github.com/user-attachments/assets/912e272a-35c3-440c-b378-3c20e87e5922)

**Trace 2 :**

![image](https://github.com/user-attachments/assets/ababe386-17d5-4def-a8b6-b745be8fee2d)

***
**Analyse des traces SMTP et IMAP**
***

Trace 1 (`SMTP`) : Cette trace montre l'envoi d'un e-mail en utilisant le protocole `SMTP`.

Analyse de l'échange `SMTP `:

      1. Connexion TCP : Un échange de type `3-way handshake` entre le `client (192.168.0.11)` et le `serveur (192.168.0.5)`.
      2. HELO : Le client se présente au serveur.
      3. MAIL FROM : L'expéditeur est spécifié.
      4. RCPT TO : Le destinataire est défini.
      5. DATA : L'envoi du corps du mail.
      6. QUIT : La session `SMTP `est terminée.

Trace 2 (`IMAP`) : Cette trace montre la récupération d'e-mails à l'aide du protocole `IMAP`.

Analyse de l'échange `IMAP `:

      1. Connexion TCP : Établissement de la connexion entre le client et le serveur.
      2. LOGIN : L'utilisateur s'authentifie.
      3. SELECT INBOX : Accès a la boîte de réception.
      4. FETCH : Récupération des e-mails depuis le serveur.
      5. LOGOUT : Fin de la session `IMAP`.



***
**Analyse des rôles client et serveur :**
***


 - `Client (192.168.0.11)` : Il s'agit de la machine qui initie la connexion, que ce soit pour l'envoi ou la lecture d'un e-mail.
 - `Serveur (192.168.0.5)` : C'est la machine qui reçoit les requêtes `SMTP `ou `IMAP `et qui gère la transmission des mails ou leur récupération depuis la boîte aux lettres.

***
**Analyse des en-têtes des protocoles SMTP et IMAP :**
***


**Pour SMTP** :

*    TCP Header :
       - Ports : `43412 → 25` pour SMTP.
       - Flags : `SYN`, `ACK`, `FIN `sont utilisés pour la gestion de la connexion.

*    SMTP Header :
       - Commandes : `HELO`, `MAIL FROM`, `RCPT TO`, `DATA`, `QUIT`.
       - Exemple :
            1. `MAIL FROM : toto` spécifie l'expéditeur.
            2. `RCPT TO : tutu` définit le destinataire.

Pour IMAP :

*    TCP Header :
       - Ports : `54882 → 143` pour IMAP.

*    IMAP Header :
       - Commandes : `LOGIN`, `SELECT INBOX`, `FETCH`, `LOGOUT`.

***
**Protocole de transport et ports associés :**
***

* `SMTP `:

   - Protocole de transport : `TCP`.
   - Port : 25.
   - Justification : Le `port 25` est le port par défaut utilisé pour la transmission des emails via `SMTP`.

* `IMAP `:

   - Protocole de transport : `TCP`.
   - Port : 143.
   - Justification : Le `port 143` est destiné à `IMAP`, facilitant la consultation des mails sur le serveur.

***
**Analyse de l'envoi d'un mail via SMTP :**
***

* **Envoi de mail (`SMTP`)** :

   - L'échange complet entre le client et le serveur pour l'envoi d'un mail est observé. Les commandes `MAIL FROM`, `RCPT TO`, et `DATA `détaillent la composition et la transmission du message.

* **Détails clés** :

      - Adresse source : toto@woodtoys.lab
      - Adresse destinataire : tutu
      - Contenu : Le corps du mail est clairement inclus dans la commande `DATA`, indiquant le message envoyé.

![image](https://github.com/user-attachments/assets/3c356dec-ce5e-4ca8-bdf1-2d78579d1277)


***
**Analyse de la lecture d'un mail via IMAP :**
***

* **Lecture du mail (`IMAP`)** :

   - La trace affiche l'accès à la boîte de réception, l'extraction des messages via la commande `FETCH`, et la déconnexion confirmée avec `LOGOUT`.* * * 
* **Détails importants** :

   - Les commandes `SELECT INBOX` et `FETCH `permettent de lire les messages.
   - Le contenu récupéré comprend les en-têtes et le texte du mail.

![image](https://github.com/user-attachments/assets/979c585e-c0ff-4735-bde3-e86d2ec3dd4d)


***
**Résumé des processus SMTP et IMAP :**
***

* **Échange SMTP** :
    - Port : 25 (`TCP`)
    - Processus : `Connexion → HELO → MAIL FR → RCPT TO → DATA → QUIT`

* **Échange IMAP** :
    - Port : 143 (`TCP`)
   Processus : `Connexion → LOGIN → SELECT INBOX → FETCH → LOGOUT`

