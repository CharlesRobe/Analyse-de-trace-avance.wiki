
# **Rapport d’Analyse et de Résolution de Problème Réseau**

## 📌 **Identification du problème**  
On s'aperçoit déjà qu'on n'arrive pas à démarrer le service Apache2, ce qui empêche le serveur web de fonctionner correctement.

![Capture d'écran 2024-12-22 184916](https://github.com/user-attachments/assets/efacb185-0bbf-4ec3-9e43-e96f530b640f)

Une fois ce premier problème résolu, on constate également qu’il est impossible d’atteindre [www.woodytoys.lab](http://www.woodytoys.lab/).

![Capture d'écran 2024-12-22 192335](https://github.com/user-attachments/assets/01e10b5b-d2f8-4813-9450-77b7490cee7d)

Quand on parvient finalement à y accéder, on obtient un message "Connection refused".

![Capture d'écran 2024-12-23 004425](https://github.com/user-attachments/assets/16fc70d4-8f72-44d4-91d6-f3fe211235ea)

Enfin, le raccourci http://www/ ne fonctionne pas.

![Capture d'écran 2024-12-23 012956](https://github.com/user-attachments/assets/6e1a0a7f-4df3-4e39-b4b2-32c8e8f36ce1)

---

## 🛠️ **Collecte des symptômes**  

### **1. Apache2ctl**
- **Nom de l’outil :** Apache2ctl  
- **Machine/Lien concerné :** serveur www 
- **Paramètres utilisés :** `start`  
- **Capture d’écran de la sortie :**  

  ![Capture d'écran 2024-12-22 184916](https://github.com/user-attachments/assets/f4bb2d54-ab1b-478a-ac2c-c1353708ee34)

- **Analyse de la sortie :**  
  On peut voir qu’il manque les dossiers `/var/www/html/www` et `/var/log/apache2/www`.  

### **2. Ping**
- **Machine/Lien concerné :** PC Directeur 192.168.0.10  
- **Paramètres utilisés :** `www.google.com`, `www.woodytoys.lab`, `mail.woodytoys.lab`  
- **Capture d’écran de la sortie :**  

  ![Capture d'écran 2024-12-22 193343](https://github.com/user-attachments/assets/30e7268e-210a-4022-9a43-5c9558b5a841)

- **Analyse de la sortie :**  
  - `www.google.com` et `mail.woodytoys.lab` fonctionnent correctement.  
  - Pour `www.woodytoys.lab`, on obtient "Destination host unreachable".  
  - La requête essaie de joindre l’adresse 192.168.0.7 au lieu de 192.168.0.4 (l’adresse réelle du serveur www).  
  - On en déduit que l’erreur se situe probablement dans le fichier de zone du SOA.

### **3. Wireshark** 
- **Machine/Lien concerné :** capture sur le lien entre le résolveur (192.168.0.2) et le switch  
- **Paramètres utilisés :** filtre sur le DNS  
- **Capture d’écran de la sortie :**  

  ![Capture d'écran 2024-12-23 002537](https://github.com/user-attachments/assets/ccbc7da2-6192-4cca-9814-8731356af77c)

- **Analyse de la sortie :**  
  - L’échange se déroule normalement.  
  - Au moment où le résolveur interroge le SOA pour obtenir l’IP de `www.woodytoys.lab`, le SOA renvoie `192.168.0.7` au lieu de `192.168.0.4`.  
  - Grâce à cette capture, on est sûr que le problème provient du SOA.

### **4. Dig**
- **Machine/Lien concerné :** PC Directeur 192.168.0.10  
- **Paramètres utilisés :** `www.woodytoys.lab`  
- **Capture d’écran de la sortie :**  

  ![Capture d'écran 2024-12-22 193343](https://github.com/user-attachments/assets/530d0637-e373-48ae-956c-f6f636c10ea6)

- **Analyse de la sortie :**  
  - Le résultat de la commande `dig` affiche un "1" dans la section Additional, ce qui n’est pas censé se produire (il devrait seulement renvoyer l’adresse IP prévue).  
  - L’adresse IP retournée pour `www.woodytoys.lab` est `192.168.0.7`.  
  - Cette IP est incorrecte car la machine www se trouve à `192.168.0.4`.  
  - L’erreur se situe donc dans la configuration de la zone du SOA.

### **5. Apache2ctl**
- **Machine/Lien concerné :** Machine www
- **Paramètres utilisés :** `-S`  
- **Capture d’écran de la sortie :**  

  ![Capture d'écran 2024-12-23 004242](https://github.com/user-attachments/assets/b1a11130-089b-403e-b697-64fbce8b79e2)

- **Analyse de la sortie :**  
  - L’adresse d’écoute du *Virtual Host* est définie à `127.0.0.1:80`.  
  - Il n’écoute donc que les requêtes provenant de sa propre machine (localhost).

### **6. Netstat**
- **Machine/Lien concerné :** Machine *www*  
- **Paramètres utilisés :** `-nltp`  
- **Capture d’écran de la sortie :**  

  ![Capture d'écran 2024-12-23 004844](https://github.com/user-attachments/assets/1fd5b2a4-d3b8-4300-b26c-614bdf8492bf)

- **Analyse de la sortie :**  
  - Le processus `apache2` n’écoute que sur le port `80` de l’interface `127.0.0.1` (adresse locale).

### **7. Wireshark** 
- **Machine/Lien concerné :** connexion entre le switch et le résolveur  
- **Paramètres utilisés :** filtre sur le DNS après un `ping www`  
- **Capture d’écran de la sortie :**  

  ![Capture d'écran 2024-12-23 013134](https://github.com/user-attachments/assets/a33f2200-1711-477d-8528-166cba2275d6)

- **Analyse de la sortie :**  
  - Quand la requête part du poste “atelier”, elle interroge `woodytoys.lat` au lieu de `woodytoys.lab`.  
  - Comme cette extension `lat` n’a pas été saisie manuellement, c’est vraisemblablement le `domain-name` défini dans le *DHCP* qui force l’ajout de cette extension erronée.  
  - Le problème vient donc probablement de la valeur de `domain-name` dans la configuration du DHCP.

---

## 📝 **Description du problème**  

### **Problème 1**  
- **Localisation de l’erreur :**  dans le répertoire `apache2` du dossier `/var` sur la machine www  

  ![Capture d'écran 2024-12-22 191109ocp](https://github.com/user-attachments/assets/cc8e42c8-f496-4165-9257-eae60aee04a9)

- **Lien entre les symptômes et l’erreur :**  
  - L’absence du dossier `www` dans les fichiers de configuration pose problème, car le fichier de configuration du site www le recherche pour sauvegarder les logs.  
  - Le serveur www refuse alors de démarrer puisqu’il ne sait pas où écrire les logs.

### **Problème 2**  
- **Localisation de l’erreur :**  dans le dossier `html` → `www` → `apache2` → `etc` (machine www)  

  ![image](https://github.com/user-attachments/assets/656592aa-24d4-46e0-83e3-8aea5eecc392)

- **Lien entre les symptômes et l’erreur :**  
  - L’absence du dossier `www` dans `/var/www/html` implique qu’aucune page d’accueil (index.html) ne peut être servie.  
  - Le serveur ne trouvant pas son dossier racine (`DocumentRoot`), il ne peut pas démarrer.

### **Problème 3**  
- **Localisation de l’erreur :**  dans le fichier de zone `woodytoys.lab` du SOA  

  ![Capture d'écran 2024-12-23 002627](https://github.com/user-attachments/assets/13968657-d6f0-4bb3-8a6b-ee2336a0455a)

- **Lien entre les symptômes et l’erreur :**  
  - Le SOA renvoie `192.168.0.7` au lieu de `192.168.0.4`.  
  - Aucune machine n’étant configurée à cette adresse, la requête échoue.

### **Problème 4**  
- **Localisation de l’erreur :**  dans le fichier `www-woodytoys-lab.conf` du serveur www

  ![Capture d'écran 2024-12-23 005021](https://github.com/user-attachments/assets/e05be843-05dd-49fb-8105-2717b53240ab)

  et dans `ports.conf` du serveur www :

  ![image](https://github.com/user-attachments/assets/cab43cc4-7086-4876-a3e0-b9838f7bae76)

- **Lien entre les symptômes et l’erreur :**  
  - Le `<VirtualHost 127.0.0.1:80>` limite l’écoute à l’interface `127.0.0.1`.  
  - De plus, dans `ports.conf`, la directive `Listen 127.0.0.1:80` signifie que seul l’hôte local peut accéder au serveur.  
  - Les autres machines ne peuvent donc pas joindre le serveur 

### **Problème 5**  
- **Localisation de l’erreur :** dans le fichier `dhcpd.conf` du DHCP  

  ![Capture d'écran 2024-12-23 014309](https://github.com/user-attachments/assets/f0a982d9-11d7-48e4-9c85-b8b6e432c0b7)

- **Lien entre les symptômes et l’erreur :**  
  - `domain-name "woodytoys.tab";` provoque l’ajout de `.lat` lorsqu’on utilise une URL courte (short URL).  
  - Cela crée une incohérence avec le domaine réel `.lab`.

---

## 💡 **Proposition de solution**  

### **Problème 1**  
- **Actions correctives proposées :**  
  - Ajouter le dossier `www` dans `/var/log/apache2/`.

  ![Capture d'écran 2024-12-24 183042](https://github.com/user-attachments/assets/28990ff6-eb40-4c4a-95fd-396ffb8311ad)

- **Validation de la résolution :**  
  - **Commandes utilisées :** `apache2ctl start`  
  - **Preuve avec output :**  

    ![Capture d'écran 2024-12-24 183052](https://github.com/user-attachments/assets/0285da9f-2762-4670-962f-46466b7cd3ee)

### **Problème 2**  
- **Actions correctives proposées :**  
  - Ajouter le dossier `www` dans `/var/www/html`, ainsi que le fichier `index.html`.

  ![image](https://github.com/user-attachments/assets/3411c863-c8b8-42a9-9767-0c2e31b3e8a3)

- **Validation de la résolution :**  
  - **Commandes utilisées :** `apache2ctl start`  
  - **Preuve avec output :**  

    ![image](https://github.com/user-attachments/assets/875fe906-c7b6-43a5-ab5d-57be72d87892)

### **Problème 3**  
- **Actions correctives proposées :**  
  - Modifier l’IP `192.168.0.7` en `192.168.0.4` dans le fichier de zone du SOA.

  ![Capture d'écran 2024-12-23 002652](https://github.com/user-attachments/assets/116cb361-66c0-4254-a04c-d39cf902b2c6)

- **Validation de la résolution :**  
  - **Commandes utilisées :** `ping www.woodytoys.lab`  
  - **Preuve avec output :**  

    ![Capture d'écran 2024-12-23 003510](https://github.com/user-attachments/assets/bc63d220-6cf8-41f2-b824-e79aa5eb687c)

### **Problème 4**  
- **Actions correctives proposées :**  
  - Dans `www-woodytoys-lab.conf`, remplacer `127.0.0.1:80` par `*:80`.

    ![Capture d'écran 2024-12-23 005055](https://github.com/user-attachments/assets/0c5c4ed1-e88c-485d-87aa-ff90eb3f6c42)

  - Dans `ports.conf`, remplacer `Listen 127.0.0.1:80` par `Listen *:80`.

    ![Capture d'écran 2024-12-23 010143](https://github.com/user-attachments/assets/e0a0c34e-0d32-4e19-8477-33f9f6a2dded)

- **Validation de la résolution :**  
  - **Commandes utilisées :** `links www.woodytoys.lab`  
  - **Preuve avec output :**  

    ![Capture d'écran 2024-12-23 014543](https://github.com/user-attachments/assets/cbfa9356-a89d-4e9b-8fb3-a436f9e2df66)

### **Problème 5**  
- **Actions correctives proposées :**  
  - Dans `dhcpd.conf`, modifier `domain-name "woodytoys.tab";` en `domain-name "woodytoys.lab";`.

  ![image](https://github.com/user-attachments/assets/ce92b06d-1b32-4a13-a440-e6f873edd865)

- **Validation de la résolution :**  
  - **Commandes utilisées :** `links http://www`  
  - **Preuve avec output :**  

    ![Capture d'écran 2024-12-23 014543](https://github.com/user-attachments/assets/cbfa9356-a89d-4e9b-8fb3-a436f9e2df66)

