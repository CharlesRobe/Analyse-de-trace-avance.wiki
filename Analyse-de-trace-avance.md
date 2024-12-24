# Rapport d'Analyse et de Résolution de Problème Réseau

## 📌 **Identification du problème**  
En voulant lancer le serveur www on s'apercoit que celui ci manque de le repaertoir www pour les pages html et aussi celui pour les logs.
![Capture d'écran 2024-12-22 184916](https://github.com/user-attachments/assets/efacb185-0bbf-4ec3-9e43-e96f530b640f)

Une voit ce problème réglé on s'apercoit aussi qu'on n'arrive pas à atteintre www.woodytoys.lab.

![Capture d'écran 2024-12-22 192335](https://github.com/user-attachments/assets/01e10b5b-d2f8-4813-9450-77b7490cee7d)

Une voit qu'on y a accès on recoit un "Connection refused"
![Capture d'écran 2024-12-23 004425](https://github.com/user-attachments/assets/16fc70d4-8f72-44d4-91d6-f3fe211235ea)


Et le dernier problème est que le raccourci http://www ne fonctionne pas.

![Capture d'écran 2024-12-23 012956](https://github.com/user-attachments/assets/6e1a0a7f-4df3-4e39-b4b2-32c8e8f36ce1)

---

## 🛠️ **Collecte des symptômes**  
### Outils d'investigation  


- **Machine/Lien concerné :**
- **Paramètres utilisés :** 
- **Capture d'écran de l'output :**  
- **Analyse de l'output:**

### Apache2ctl :

- **Nom de l'outil :** Apach2ctl
- **Machine/Lien concerné :** serveur www
- **Paramètres utilisés :** start
- **Capture d'écran de l'output :**  
![Capture d'écran 2024-12-22 184916](https://github.com/user-attachments/assets/f4bb2d54-ab1b-478a-ac2c-c1353708ee34)

- **Analyse de l'output :**  On peut voir qu'il manque le dossier /var/www/html/www et var/log/apach2ctl/www.

### ping:
- **Machine/Lien concerné :** pc directeur 192.168.0.10
- **Paramètres utilisés :** www.google.com, www.woodytoys.lab, mail.woodytoys.lab
- **Capture d'écran de l'output :**  
![Capture d'écran 2024-12-22 193343](https://github.com/user-attachments/assets/30e7268e-210a-4022-9a43-5c9558b5a841)

- **Analyse de l'output :**  
On peut voir que www.google.com et mail.woodytoys.lab fonctionne par contre pour www.woodytoys.lab on a une erreur "Destination host unrachable". On peut voir qu'il essaye de joindre 192.168.0.7 à la place de 192.168.0.4 qui est l'addresse du serveur www. On peut en déduire que l'erreur se trouve probablement dans le fichier de zone du soa.


### Wireshark : 
- **Machine/Lien concerné :** Capture sur le lien entre le resolveur (192.168.0.2) et le switch
- **Paramètres utilisés :** Filtre sur le dns
- **Capture d'écran de l'output :**  
![Capture d'écran 2024-12-23 002537](https://github.com/user-attachments/assets/ccbc7da2-6192-4cca-9814-8731356af77c)

- **Analyse de l'output :**  On peut remaquer que l'échanges se déroule noramelemnt mais au moment ou le resolveur interoge le soa pour obtenir l'ip de www.woodytoys.lab celui renvoie 192.168.0.7 au lieu de 192.168.0.4. Grace a ça on est sur que le problème vient du soa.

### Dig


- **Machine/Lien concerné :** Pc directeur 192.168.0.10
- **Paramètres utilisés :** www.woodytoys.lab
- **Capture d'écran de l'output :**  ![Capture d'écran 2024-12-22 193343](https://github.com/user-attachments/assets/530d0637-e373-48ae-956c-f6f636c10ea6)

- **Analyse de l'output:** On peut voir que le dig renvoie un 1 dans additional ce qui n'est pas censé arrivé car il doit juste renvoyer la réponse prévu (l'addresse ip). Et on peut voir que l'addresse ip enregistré pour www.woodytoys.lab est 192.168.0.7. CElle ci est incorrecte car la machine www se trouve en 192.168.0.4. Ce qui nous indique que l'erreur se trouve dans la config dans le soa.

### Apache2ctl
- **Machine/Lien concerné :** Machine www
- **Paramètres utilisés :** -S
- **Capture d'écran de l'output :**  
![Capture d'écran 2024-12-23 004242](https://github.com/user-attachments/assets/b1a11130-089b-403e-b697-64fbce8b79e2)

- **Analyse de l'output:** On peut voir que l'addresse du virtual virtual host ecoute est 127.0.0.1:80. Il n'écoute donc que ce qui vient de sa propre machine.

### Netstat 


- **Machine/Lien concerné :** Machine www
- **Paramètres utilisés :** -nltp
- **Capture d'écran de l'output :**  

![Capture d'écran 2024-12-23 004844](https://github.com/user-attachments/assets/1fd5b2a4-d3b8-4300-b26c-614bdf8492bf)

- **Analyse de l'output:**



**Liste des outils potentiels :**  
- Wireshark  
- ping  
- traceroute  
- ip a  
- dig/nslookup  
- netstat  
- Affichage de fichiers systèmes  
- Affichage de logs  
- nmap  

---

## 📝 **Description du problème**  
### Problème 1
- **Localisation de l'erreur :**  Dans le dossier apach2 du dossier var dans la machine www
![Capture d'écran 2024-12-22 191109ocp](https://github.com/user-attachments/assets/cc8e42c8-f496-4165-9257-eae60aee04a9)

- **Lien entre les symptômes et l'erreur :**  Le fait que le www n'ai pas de dossier www dans les fichier pose probleme car le fihcier de conf du site www cherche ce dossier pour pouvoir démaréer car il est configurer pour sauvegarder les logsd à cet endroit. Le www refuse alors de démaré car il n'a rien pour enregistrer les logs

### Problème 2
- **Localisation de l'erreur :**  Dans le dossier html du dossier www du dossier apach 2 du dossier etc dans la machine www
- **Lien entre les symptômes et l'erreur :**  Comme le dossier www dans html n'existye pas le chemin vers la page d'acceuil en html qui est censé se trouver dans html/www ne peut pas s'y trouver. Le serveur ne pouvant accéder a se dossier ne peut pas démarrer.

### Problème 3
- **Localisation de l'erreur :**  Dans le fichier de zone woodytoys.lab dans le soa
![Capture d'écran 2024-12-23 002627](https://github.com/user-attachments/assets/13968657-d6f0-4bb3-8a6b-ee2336a0455a)

- **Lien entre les symptômes et l'erreur :**  Quand on interogze le soa pour recoir l'ip de la mahcine celui ci renvoie 192.168.0.7 sauf qu'aucune machine ne s'y trouve donc quand le pc va interoger 192.168.0.7 il n'y trouvera rien.

### Problème 4
- **Localisation de l'erreur :**  Dans le fichier www-woodytoys-lab.conf du soa
![Capture d'écran 2024-12-23 005021](https://github.com/user-attachments/assets/e05be843-05dd-49fb-8105-2717b53240ab) et dans le port.conf du soa 
![Capture d'écran 2024-12-23 010143](https://github.com/user-attachments/assets/24e17666-5367-4c4c-a99d-766f8422618f)

- **Lien entre les symptômes et l'erreur :**  dans www-woodytoys-lab <virualhost 127.0.0.1:80> ne permet l'ecoute que sur le port 80 de la machine. Donc les autres machines qui ont d'autre ip ne pourront pas y accéder. et dans port.conf Listen 127.0.0.1:80 ecoute que la machine elle même

---

## 💡 **Proposition de solution**  
### Probleme 1
- **Actions correctives proposées :**  
- **Validation de la résolution :**  
    - Commandes utilisées :  
    - Preuve avec output :  
### Probleme 2
- **Actions correctives proposées :**  
- **Validation de la résolution :**  
    - Commandes utilisées :  
    - Preuve avec output :  
### Probleme 3

- **Actions correctives proposées :**  Il faut modifier le 192.168.0.7 en 192.168.0.4

![Capture d'écran 2024-12-23 002652](https://github.com/user-attachments/assets/116cb361-66c0-4254-a04c-d39cf902b2c6)

- **Validation de la résolution :**  
    - Commandes utilisées :  ping www.woodytoys.lab
    - Preuve avec output :  
![Capture d'écran 2024-12-23 003510](https://github.com/user-attachments/assets/bc63d220-6cf8-41f2-b824-e79aa5eb687c)


### Probleme 4
- **Actions correctives proposées :**  modifier le 127.0.0.1:80 en *:80
![Capture d'écran 2024-12-23 005055](https://github.com/user-attachments/assets/0c5c4ed1-e88c-485d-87aa-ff90eb3f6c42)
Et aussi dans le port.conf modifier Listen 

![Capture d'écran 2024-12-23 010143](https://github.com/user-attachments/assets/e0a0c34e-0d32-4e19-8477-33f9f6a2dded)


- **Validation de la résolution :**  
    - Commandes utilisées :  
    - Preuve avec output :  


