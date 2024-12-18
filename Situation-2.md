Nom : Zebiri Saad, Nzeyimana Akbar

Classe : 2TM2

Date : 18/12/2024

# Identification du problème 

le site principal http://www.woodytoys.lab renvoie une `erreur 404 Not Found` lorsqu'on accède à l'URL racine. Cependant, la page d'accueil est accessible directement via http://www.woodytoys.lab/index.html, ce qui indique que le fichier index.html existe bien. En parallèle, le site `blog.woodytoys.lab` fonctionne correctement et affiche son contenu sans problème.

# Symptome observés

### 1. Verification de la connectivité grace aux ping et wireshark 

Nous avons commencer avec des tests de ping vers www.woodytoys.lab et `blog.woodytoys.lab`, les resultats nous montrent que les deux adresses sont accessibles. Les réponses ICMP sont bien reçues depuis l'adresse `192.168.0.4`, avec des temps de réponse cohérents et sans perte de paquets. Cela confirme que la connectivité réseau est opérationnelle et que le serveur répond correctement aux requêtes ping.

![image](https://github.com/user-attachments/assets/f729a5c2-8ab6-4922-9569-8319e3d20702)


![Capture d'écran 2024-12-18 233026](https://github.com/user-attachments/assets/0c991354-bc2e-457f-b4da-b0db1067decb)

### 2. Vérification des résolutions DNS

Les commandes dig confirment que la résolution DNS fonctionne correctement. www.woodytoys.lab pointe vers 192.168.0.4, et blog.woodytoys.lab utilise un CNAME pour la même adresse IP.

![image](https://github.com/user-attachments/assets/b6725d07-f8a5-4a8a-aa13-04aec6c76628)

![image](https://github.com/user-attachments/assets/0879aa91-4dbd-4d19-a150-9fe4cd0f707a)

### 3. Vérification des services web 

* Nous avons utilisés `apache2ctl start` pour demarrer le serveur Apache, nous 
    pouvons vérifer avec `ps -A` que ca confirme le demarage du service Apache2 

![Capture d'écran 2024-12-18 235112](https://github.com/user-attachments/assets/67551243-c48e-46f2-a31a-2d2d884a09f3)

* Nous avons aussi  utilisé `netstat -nltpu` et `apache2ctl -S` pour vérifier que le service Apache est actif, qu'il écoute bien sur le port 80 et que la configuration des Virtual Hosts est correcte pour le site `www.woodytoys.lab`

![image](https://github.com/user-attachments/assets/95639283-3148-4767-afc7-c20076969b6d)

![image](https://github.com/user-attachments/assets/3499139c-fcdb-4930-b0be-6ac719cd8acc)

Les commandes netstat -nltpu et apache2ctl -S montrent qu'Apache est bien actif et écoute sur le port 80. 

### 4. Vérification des réponses HTTP 

Nous avons utilisé links vérifier l'accessibilité de nos pages

```
links http://www.woodytoys.lab
links http://blog.woodytoys.lab

```

`links www.woodytoys.lab ↓↓`

![image](https://github.com/user-attachments/assets/2021fc47-d6ea-4e83-bed7-873bafb729da)

`links blog.woodytoys.lab ↓↓`

![image](https://github.com/user-attachments/assets/86f22af8-a13c-4dac-b8eb-12029475a0c5)



Nous avons aussi analysés les paquet wireshark  : 

![image](https://github.com/user-attachments/assets/7fa94570-2a73-4537-be8a-fbc1c3b1ad54)

![image](https://github.com/user-attachments/assets/440505ad-a654-477b-9c69-f10e3ef13874)

Les captures montrent que blog.woodytoys.lab est accessible et fonctionne correctement via le protocole HTTP, mais www.woodytoys.lab renvoie des erreurs TCP retransmises et une erreur 404 Not Found. Les requêtes DNS pour les deux sites résolvent correctement vers 192.168.0.4, confirmant que le problème est lié à la configuration du serveur web Apache ou des Virtual Hosts pour www.woodytoys.lab, et non à la connectivité réseau ou au DNS.

### 5. Vérification configuration Apache  

![image](https://github.com/user-attachments/assets/83a98400-a3f0-4db8-9f6c-762675ee96e1)

Le fichier de configuration `www-woodytoys-lab.conf` montre que le Virtual Host pour www.woodytoys.lab écoute bien sur le port 80. Cependant, la directive `DirectoryIndex` est définie sur `home.html` au lieu de `index.html`, ce qui explique pourquoi l'accès à http://www.woodytoys.lab ne trouve pas le fichier par défaut. Pour résoudre ce problème, il faut modifier `DirectoryIndex` en `index.html`.

# Description du Probleme 

Lorsque l’on tente d’accéder au site principal www.woodytoys.lab, une erreur `404 Not Found` apparaît, alors que la page d'accueil existe bien. En examinant la configuration Apache, il s’avère que la directive `DirectoryIndex` pointe vers `home.html` au lieu de `index.html`, ce qui empêche le serveur de trouver automatiquement le bon fichier à afficher à l'URL racine.

# Proposition de solution 

Pour résoudre ce problème, il faut corriger la directive DirectoryIndex dans le fichier de configuration du Virtual Host www-woodytoys-lab.conf

1. On va commencer par modifier la directive DirectoryIndex

![image](https://github.com/user-attachments/assets/e703795c-d7a9-4c02-b353-c9507760117c)

![image](https://github.com/user-attachments/assets/f785b261-9990-4afe-b637-b1f2cbf11225)

2. Nous allons redemarrer le serveur Apache et tester à nouveau l'accés au site www.woodytoys.lab avec links 

Pour redemarrer : 
```
apache2ctl restart 

```
Links : 
```
links http://www.woodytoys.lab

```

![image](https://github.com/user-attachments/assets/00c297c1-1a20-4416-be09-b56c4e48032a)

Tout fonctionne parfaitement maintenant 
